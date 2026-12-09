---
title: "mongo_fdw"
linkTitle: "mongo_fdw"
description: "MongoDB 外部数据包装器"
weight: 8700
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/EnterpriseDB/mongo_fdw">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">EnterpriseDB/mongo_fdw</div>
    <div class="ext-card__desc">https://github.com/EnterpriseDB/mongo_fdw</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/mongo_fdw-REL-5_6_0.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">mongo_fdw-REL-5_6_0.tar.gz</div>
    <div class="ext-card__desc">mongo_fdw-REL-5_6_0.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`mongo_fdw`**](/ext/e/mongo_fdw) | `5.6.0` | <a class="ext-badge ext-badge--cate fdw" href="/ext/cate/fdw">FDW</a> | <a class="ext-badge ext-badge--license lgpl30" href="/ext/license#lgpl30">LGPL-3.0</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 8700  | [**`mongo_fdw`**](/ext/e/mongo_fdw) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`documentdb`](/ext/e/documentdb) [`pg_projection`](/ext/e/pg_projection) [`pgbson`](/ext/e/pgbson) [`jsquery`](/ext/e/jsquery) [`pgjq`](/ext/e/pgjq) [`pg_jsonschema`](/ext/e/pg_jsonschema) [`jsonschema`](/ext/e/jsonschema) [`redis_fdw`](/ext/e/redis_fdw) [`etcd_fdw`](/ext/e/etcd_fdw) [`rdf_fdw`](/ext/e/rdf_fdw) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#fdw) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `5.6.0` | {{< pgvers "19,18,17,16,15" >}} | `mongo_fdw` | - |
| [**RPM**](/ext/rpm#fdw) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `5.6.0` | {{< pgvers "19,18,17,16,15" >}} | `mongo_fdw_$v` | - |
| [**DEB**](/ext/deb#fdw) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `5.6.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-mongo-fdw` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 5 | AVAIL PGDG 5.6.0 7 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 5 | AVAIL PGDG 5.6.0 5 |
| el9.x86_64 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 10 | AVAIL PGDG 5.6.0 10 | AVAIL PGDG 5.6.0 11 | AVAIL PGDG 5.6.0 13 |
| el9.aarch64 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 10 | AVAIL PGDG 5.6.0 10 | AVAIL PGDG 5.6.0 11 | AVAIL PGDG 5.6.0 11 |
| el10.x86_64 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 10 | AVAIL PGDG 5.6.0 10 | AVAIL PGDG 5.6.0 10 | AVAIL PGDG 5.6.0 10 |
| el10.aarch64 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 10 | AVAIL PGDG 5.6.0 10 | AVAIL PGDG 5.6.0 10 | AVAIL PGDG 5.6.0 10 |
| d12.x86_64 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 |
| d12.aarch64 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 |
| d13.x86_64 | AVAIL PGDG 5.6.0 2 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 4 |
| d13.aarch64 | AVAIL PGDG 5.6.0 2 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 4 |
| u22.x86_64 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 |
| u22.aarch64 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 |
| u24.x86_64 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 |
| u24.aarch64 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 |
| u26.x86_64 | AVAIL PGDG 5.6.0 2 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 4 |
| u26.aarch64 | AVAIL PGDG 5.6.0 2 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 4 |
@ el9.x86_64 19 mongo_fdw_19 mongo_fdw_19-5.6.0-1PGDG.rhel9.9.x86_64.rpm pgdg 5.6.0 55.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/mongo_fdw_19-5.6.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 mongo_fdw_19 mongo_fdw_19-5.6.0-1PGDG.rhel9.8.x86_64.rpm pgdg 5.6.0 55.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/mongo_fdw_19-5.6.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 mongo_fdw_19 mongo_fdw_19-5.6.0-1PGDG.rhel9.7.x86_64.rpm pgdg 5.6.0 55.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/mongo_fdw_19-5.6.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 19 mongo_fdw_19 mongo_fdw_19-5.5.3-1PGSTY.el9.x86_64.rpm pigsty 5.5.3 128.0KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/mongo_fdw_19-5.5.3-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 mongo_fdw_19 mongo_fdw_19-5.6.0-1PGDG.rhel9.9.aarch64.rpm pgdg 5.6.0 53.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/mongo_fdw_19-5.6.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 mongo_fdw_19 mongo_fdw_19-5.6.0-1PGDG.rhel9.8.aarch64.rpm pgdg 5.6.0 53.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/mongo_fdw_19-5.6.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 mongo_fdw_19 mongo_fdw_19-5.6.0-1PGDG.rhel9.7.aarch64.rpm pgdg 5.6.0 53.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/mongo_fdw_19-5.6.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 19 mongo_fdw_19 mongo_fdw_19-5.5.3-1PGSTY.el9.aarch64.rpm pigsty 5.5.3 125.5KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/mongo_fdw_19-5.5.3-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 mongo_fdw_19 mongo_fdw_19-5.6.0-1PGDG.rhel10.3.x86_64.rpm pgdg 5.6.0 56.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/mongo_fdw_19-5.6.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 mongo_fdw_19 mongo_fdw_19-5.6.0-1PGDG.rhel10.2.x86_64.rpm pgdg 5.6.0 56.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/mongo_fdw_19-5.6.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 mongo_fdw_19 mongo_fdw_19-5.6.0-1PGDG.rhel10.1.x86_64.rpm pgdg 5.6.0 56.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/mongo_fdw_19-5.6.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 19 mongo_fdw_19 mongo_fdw_19-5.5.3-1PGSTY.el10.x86_64.rpm pigsty 5.5.3 129.0KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/mongo_fdw_19-5.5.3-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 mongo_fdw_19 mongo_fdw_19-5.6.0-1PGDG.rhel10.3.aarch64.rpm pgdg 5.6.0 54.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/mongo_fdw_19-5.6.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 mongo_fdw_19 mongo_fdw_19-5.6.0-1PGDG.rhel10.2.aarch64.rpm pgdg 5.6.0 54.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/mongo_fdw_19-5.6.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 mongo_fdw_19 mongo_fdw_19-5.6.0-1PGDG.rhel10.1.aarch64.rpm pgdg 5.6.0 54.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/mongo_fdw_19-5.6.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 19 mongo_fdw_19 mongo_fdw_19-5.5.3-1PGSTY.el10.aarch64.rpm pigsty 5.5.3 126.9KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/mongo_fdw_19-5.5.3-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-mongo-fdw postgresql-19-mongo-fdw_5.6.0-1PGSTY~bookworm_amd64.deb pigsty 5.6.0 119.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/m/mongo-fdw/postgresql-19-mongo-fdw_5.6.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-mongo-fdw postgresql-19-mongo-fdw_5.6.0-1PGSTY~bookworm_arm64.deb pigsty 5.6.0 115.0KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/m/mongo-fdw/postgresql-19-mongo-fdw_5.6.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-mongo-fdw postgresql-19-mongo-fdw_5.6.0-1.pgdg13+1_amd64.deb pgdg 5.6.0 119.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-19-mongo-fdw_5.6.0-1.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-mongo-fdw postgresql-19-mongo-fdw_5.6.0-1PGSTY~trixie_amd64.deb pigsty 5.6.0 119.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/m/mongo-fdw/postgresql-19-mongo-fdw_5.6.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-mongo-fdw postgresql-19-mongo-fdw_5.6.0-1.pgdg13+1_arm64.deb pgdg 5.6.0 115.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-19-mongo-fdw_5.6.0-1.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-mongo-fdw postgresql-19-mongo-fdw_5.6.0-1PGSTY~trixie_arm64.deb pigsty 5.6.0 115.4KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/m/mongo-fdw/postgresql-19-mongo-fdw_5.6.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-mongo-fdw postgresql-19-mongo-fdw_5.6.0-1PGSTY~jammy_amd64.deb pigsty 5.6.0 130.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/m/mongo-fdw/postgresql-19-mongo-fdw_5.6.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-mongo-fdw postgresql-19-mongo-fdw_5.6.0-1PGSTY~jammy_arm64.deb pigsty 5.6.0 128.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/m/mongo-fdw/postgresql-19-mongo-fdw_5.6.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-mongo-fdw postgresql-19-mongo-fdw_5.6.0-1PGSTY~noble_amd64.deb pigsty 5.6.0 124.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/m/mongo-fdw/postgresql-19-mongo-fdw_5.6.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-mongo-fdw postgresql-19-mongo-fdw_5.6.0-1PGSTY~noble_arm64.deb pigsty 5.6.0 121.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/m/mongo-fdw/postgresql-19-mongo-fdw_5.6.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-mongo-fdw postgresql-19-mongo-fdw_5.6.0-1.pgdg26.04+1_amd64.deb pgdg 5.6.0 118.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-19-mongo-fdw_5.6.0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-mongo-fdw postgresql-19-mongo-fdw_5.6.0-1PGSTY~resolute_amd64.deb pigsty 5.6.0 123.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/m/mongo-fdw/postgresql-19-mongo-fdw_5.6.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-mongo-fdw postgresql-19-mongo-fdw_5.6.0-1.pgdg26.04+1_arm64.deb pgdg 5.6.0 114.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-19-mongo-fdw_5.6.0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-mongo-fdw postgresql-19-mongo-fdw_5.6.0-1PGSTY~resolute_arm64.deb pigsty 5.6.0 121.8KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/m/mongo-fdw/postgresql-19-mongo-fdw_5.6.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.6.0-1PGDG.rhel8.10.x86_64.rpm pgdg 5.6.0 58.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/mongo_fdw_18-5.6.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-7PGDG.rhel8.10.x86_64.rpm pgdg 5.5.3 55.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/mongo_fdw_18-5.5.3-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-6PGDG.rhel8.10.x86_64.rpm pgdg 5.5.3 55.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/mongo_fdw_18-5.5.3-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-2PGDG.rhel8.x86_64.rpm pgdg 5.5.3 54.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/mongo_fdw_18-5.5.3-2PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.6.0-1PGDG.rhel8.10.aarch64.rpm pgdg 5.6.0 55.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/mongo_fdw_18-5.6.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-7PGDG.rhel8.10.aarch64.rpm pgdg 5.5.3 53.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/mongo_fdw_18-5.5.3-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-6PGDG.rhel8.10.aarch64.rpm pgdg 5.5.3 53.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/mongo_fdw_18-5.5.3-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-2PGDG.rhel8.aarch64.rpm pgdg 5.5.3 52.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/mongo_fdw_18-5.5.3-2PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.6.0-1PGDG.rhel9.9.x86_64.rpm pgdg 5.6.0 55.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/mongo_fdw_18-5.6.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.6.0-1PGDG.rhel9.8.x86_64.rpm pgdg 5.6.0 55.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/mongo_fdw_18-5.6.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.6.0-1PGDG.rhel9.7.x86_64.rpm pgdg 5.6.0 55.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/mongo_fdw_18-5.6.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-7PGDG.rhel9.9.x86_64.rpm pgdg 5.5.3 53.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/mongo_fdw_18-5.5.3-7PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-7PGDG.rhel9.8.x86_64.rpm pgdg 5.5.3 53.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/mongo_fdw_18-5.5.3-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-7PGDG.rhel9.7.x86_64.rpm pgdg 5.5.3 53.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/mongo_fdw_18-5.5.3-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-6PGDG.rhel9.8.x86_64.rpm pgdg 5.5.3 52.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/mongo_fdw_18-5.5.3-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-6PGDG.rhel9.7.x86_64.rpm pgdg 5.5.3 52.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/mongo_fdw_18-5.5.3-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-3PGDG.rhel9.8.x86_64.rpm pgdg 5.5.3 52.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/mongo_fdw_18-5.5.3-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-2PGDG.rhel9.x86_64.rpm pgdg 5.5.3 52.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/mongo_fdw_18-5.5.3-2PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.6.0-1PGDG.rhel9.9.aarch64.rpm pgdg 5.6.0 53.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/mongo_fdw_18-5.6.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.6.0-1PGDG.rhel9.8.aarch64.rpm pgdg 5.6.0 53.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/mongo_fdw_18-5.6.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.6.0-1PGDG.rhel9.7.aarch64.rpm pgdg 5.6.0 53.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/mongo_fdw_18-5.6.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-7PGDG.rhel9.9.aarch64.rpm pgdg 5.5.3 51.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/mongo_fdw_18-5.5.3-7PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-7PGDG.rhel9.8.aarch64.rpm pgdg 5.5.3 51.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/mongo_fdw_18-5.5.3-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-7PGDG.rhel9.7.aarch64.rpm pgdg 5.5.3 51.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/mongo_fdw_18-5.5.3-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-6PGDG.rhel9.8.aarch64.rpm pgdg 5.5.3 51.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/mongo_fdw_18-5.5.3-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-6PGDG.rhel9.7.aarch64.rpm pgdg 5.5.3 51.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/mongo_fdw_18-5.5.3-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-3PGDG.rhel9.8.aarch64.rpm pgdg 5.5.3 50.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/mongo_fdw_18-5.5.3-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-2PGDG.rhel9.aarch64.rpm pgdg 5.5.3 50.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/mongo_fdw_18-5.5.3-2PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.6.0-1PGDG.rhel10.3.x86_64.rpm pgdg 5.6.0 56.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/mongo_fdw_18-5.6.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.6.0-1PGDG.rhel10.2.x86_64.rpm pgdg 5.6.0 56.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/mongo_fdw_18-5.6.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.6.0-1PGDG.rhel10.1.x86_64.rpm pgdg 5.6.0 56.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/mongo_fdw_18-5.6.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-7PGDG.rhel10.3.x86_64.rpm pgdg 5.5.3 54.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/mongo_fdw_18-5.5.3-7PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-7PGDG.rhel10.2.x86_64.rpm pgdg 5.5.3 54.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/mongo_fdw_18-5.5.3-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-7PGDG.rhel10.1.x86_64.rpm pgdg 5.5.3 54.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/mongo_fdw_18-5.5.3-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-6PGDG.rhel10.2.x86_64.rpm pgdg 5.5.3 53.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/mongo_fdw_18-5.5.3-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-6PGDG.rhel10.1.x86_64.rpm pgdg 5.5.3 53.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/mongo_fdw_18-5.5.3-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-3PGDG.rhel10.2.x86_64.rpm pgdg 5.5.3 53.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/mongo_fdw_18-5.5.3-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-2PGDG.rhel10.x86_64.rpm pgdg 5.5.3 53.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/mongo_fdw_18-5.5.3-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.6.0-1PGDG.rhel10.3.aarch64.rpm pgdg 5.6.0 54.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/mongo_fdw_18-5.6.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.6.0-1PGDG.rhel10.2.aarch64.rpm pgdg 5.6.0 54.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/mongo_fdw_18-5.6.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.6.0-1PGDG.rhel10.1.aarch64.rpm pgdg 5.6.0 54.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/mongo_fdw_18-5.6.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-7PGDG.rhel10.3.aarch64.rpm pgdg 5.5.3 52.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/mongo_fdw_18-5.5.3-7PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-7PGDG.rhel10.2.aarch64.rpm pgdg 5.5.3 52.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/mongo_fdw_18-5.5.3-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-7PGDG.rhel10.1.aarch64.rpm pgdg 5.5.3 52.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/mongo_fdw_18-5.5.3-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-6PGDG.rhel10.2.aarch64.rpm pgdg 5.5.3 52.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/mongo_fdw_18-5.5.3-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-6PGDG.rhel10.1.aarch64.rpm pgdg 5.5.3 52.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/mongo_fdw_18-5.5.3-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-3PGDG.rhel10.2.aarch64.rpm pgdg 5.5.3 52.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/mongo_fdw_18-5.5.3-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-2PGDG.rhel10.aarch64.rpm pgdg 5.5.3 52.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/mongo_fdw_18-5.5.3-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.6.0-1PGSTY~bookworm_amd64.deb pigsty 5.6.0 118.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.6.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.6.0-1PGSTY~bookworm_arm64.deb pigsty 5.6.0 114.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.6.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.6.0-1.pgdg13+1_amd64.deb pgdg 5.6.0 119.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.6.0-1.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.5.3-1.pgdg13+2_amd64.deb pgdg 5.5.3 113.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.5.3-1.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.5.3-1.pgdg13+1_amd64.deb pgdg 5.5.3 113.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.5.3-1.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.5.3-1PGSTY~trixie_amd64.deb pigsty 5.5.3 114.0KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.5.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.6.0-1.pgdg13+1_arm64.deb pgdg 5.6.0 115.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.6.0-1.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.5.3-1.pgdg13+2_arm64.deb pgdg 5.5.3 109.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.5.3-1.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.5.3-1.pgdg13+1_arm64.deb pgdg 5.5.3 109.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.5.3-1.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.5.3-1PGSTY~trixie_arm64.deb pigsty 5.5.3 110.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.5.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.6.0-1PGSTY~jammy_amd64.deb pigsty 5.6.0 130.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.6.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.6.0-1PGSTY~jammy_arm64.deb pigsty 5.6.0 127.6KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.6.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.6.0-1PGSTY~noble_amd64.deb pigsty 5.6.0 123.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.6.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.6.0-1PGSTY~noble_arm64.deb pigsty 5.6.0 121.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.6.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.6.0-1.pgdg26.04+1_amd64.deb pgdg 5.6.0 118.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.6.0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.5.3-1.pgdg26.04+2_amd64.deb pgdg 5.5.3 112.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.5.3-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.5.3-1.pgdg26.04+1_amd64.deb pgdg 5.5.3 112.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.5.3-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.5.3-1PGSTY~resolute_amd64.deb pigsty 5.5.3 118.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.5.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.6.0-1.pgdg26.04+1_arm64.deb pgdg 5.6.0 114.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.6.0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.5.3-1.pgdg26.04+2_arm64.deb pgdg 5.5.3 108.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.5.3-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.5.3-1.pgdg26.04+1_arm64.deb pgdg 5.5.3 108.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.5.3-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.5.3-1PGSTY~resolute_arm64.deb pigsty 5.5.3 115.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.5.3-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.6.0-1PGDG.rhel8.10.x86_64.rpm pgdg 5.6.0 57.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/mongo_fdw_17-5.6.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-7PGDG.rhel8.10.x86_64.rpm pgdg 5.5.3 55.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/mongo_fdw_17-5.5.3-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-6PGDG.rhel8.10.x86_64.rpm pgdg 5.5.3 55.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/mongo_fdw_17-5.5.3-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-2PGDG.rhel8.x86_64.rpm pgdg 5.5.3 54.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/mongo_fdw_17-5.5.3-2PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.6.0-1PGDG.rhel8.10.aarch64.rpm pgdg 5.6.0 55.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/mongo_fdw_17-5.6.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-7PGDG.rhel8.10.aarch64.rpm pgdg 5.5.3 53.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/mongo_fdw_17-5.5.3-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-6PGDG.rhel8.10.aarch64.rpm pgdg 5.5.3 52.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/mongo_fdw_17-5.5.3-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-2PGDG.rhel8.aarch64.rpm pgdg 5.5.3 52.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/mongo_fdw_17-5.5.3-2PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.6.0-1PGDG.rhel9.9.x86_64.rpm pgdg 5.6.0 55.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/mongo_fdw_17-5.6.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.6.0-1PGDG.rhel9.8.x86_64.rpm pgdg 5.6.0 55.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/mongo_fdw_17-5.6.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.6.0-1PGDG.rhel9.7.x86_64.rpm pgdg 5.6.0 55.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/mongo_fdw_17-5.6.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-7PGDG.rhel9.9.x86_64.rpm pgdg 5.5.3 52.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/mongo_fdw_17-5.5.3-7PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-7PGDG.rhel9.8.x86_64.rpm pgdg 5.5.3 52.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/mongo_fdw_17-5.5.3-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-7PGDG.rhel9.7.x86_64.rpm pgdg 5.5.3 52.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/mongo_fdw_17-5.5.3-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-6PGDG.rhel9.8.x86_64.rpm pgdg 5.5.3 52.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/mongo_fdw_17-5.5.3-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-6PGDG.rhel9.7.x86_64.rpm pgdg 5.5.3 52.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/mongo_fdw_17-5.5.3-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-3PGDG.rhel9.8.x86_64.rpm pgdg 5.5.3 52.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/mongo_fdw_17-5.5.3-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-2PGDG.rhel9.x86_64.rpm pgdg 5.5.3 52.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/mongo_fdw_17-5.5.3-2PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.6.0-1PGDG.rhel9.9.aarch64.rpm pgdg 5.6.0 53.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/mongo_fdw_17-5.6.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.6.0-1PGDG.rhel9.8.aarch64.rpm pgdg 5.6.0 53.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/mongo_fdw_17-5.6.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.6.0-1PGDG.rhel9.7.aarch64.rpm pgdg 5.6.0 53.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/mongo_fdw_17-5.6.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-7PGDG.rhel9.9.aarch64.rpm pgdg 5.5.3 51.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/mongo_fdw_17-5.5.3-7PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-7PGDG.rhel9.8.aarch64.rpm pgdg 5.5.3 51.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/mongo_fdw_17-5.5.3-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-7PGDG.rhel9.7.aarch64.rpm pgdg 5.5.3 51.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/mongo_fdw_17-5.5.3-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-6PGDG.rhel9.8.aarch64.rpm pgdg 5.5.3 51.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/mongo_fdw_17-5.5.3-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-6PGDG.rhel9.7.aarch64.rpm pgdg 5.5.3 51.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/mongo_fdw_17-5.5.3-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-3PGDG.rhel9.8.aarch64.rpm pgdg 5.5.3 50.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/mongo_fdw_17-5.5.3-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-2PGDG.rhel9.aarch64.rpm pgdg 5.5.3 50.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/mongo_fdw_17-5.5.3-2PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.6.0-1PGDG.rhel10.3.x86_64.rpm pgdg 5.6.0 56.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/mongo_fdw_17-5.6.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.6.0-1PGDG.rhel10.2.x86_64.rpm pgdg 5.6.0 56.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/mongo_fdw_17-5.6.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.6.0-1PGDG.rhel10.1.x86_64.rpm pgdg 5.6.0 56.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/mongo_fdw_17-5.6.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-7PGDG.rhel10.3.x86_64.rpm pgdg 5.5.3 54.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/mongo_fdw_17-5.5.3-7PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-7PGDG.rhel10.2.x86_64.rpm pgdg 5.5.3 54.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/mongo_fdw_17-5.5.3-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-7PGDG.rhel10.1.x86_64.rpm pgdg 5.5.3 54.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/mongo_fdw_17-5.5.3-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-6PGDG.rhel10.2.x86_64.rpm pgdg 5.5.3 53.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/mongo_fdw_17-5.5.3-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-6PGDG.rhel10.1.x86_64.rpm pgdg 5.5.3 53.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/mongo_fdw_17-5.5.3-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-3PGDG.rhel10.2.x86_64.rpm pgdg 5.5.3 53.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/mongo_fdw_17-5.5.3-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-2PGDG.rhel10.x86_64.rpm pgdg 5.5.3 53.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/mongo_fdw_17-5.5.3-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.6.0-1PGDG.rhel10.3.aarch64.rpm pgdg 5.6.0 54.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/mongo_fdw_17-5.6.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.6.0-1PGDG.rhel10.2.aarch64.rpm pgdg 5.6.0 54.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/mongo_fdw_17-5.6.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.6.0-1PGDG.rhel10.1.aarch64.rpm pgdg 5.6.0 54.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/mongo_fdw_17-5.6.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-7PGDG.rhel10.3.aarch64.rpm pgdg 5.5.3 52.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/mongo_fdw_17-5.5.3-7PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-7PGDG.rhel10.2.aarch64.rpm pgdg 5.5.3 52.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/mongo_fdw_17-5.5.3-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-7PGDG.rhel10.1.aarch64.rpm pgdg 5.5.3 52.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/mongo_fdw_17-5.5.3-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-6PGDG.rhel10.2.aarch64.rpm pgdg 5.5.3 52.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/mongo_fdw_17-5.5.3-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-6PGDG.rhel10.1.aarch64.rpm pgdg 5.5.3 52.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/mongo_fdw_17-5.5.3-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-3PGDG.rhel10.2.aarch64.rpm pgdg 5.5.3 51.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/mongo_fdw_17-5.5.3-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-2PGDG.rhel10.aarch64.rpm pgdg 5.5.3 52.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/mongo_fdw_17-5.5.3-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.6.0-1PGSTY~bookworm_amd64.deb pigsty 5.6.0 118.6KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.6.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.6.0-1PGSTY~bookworm_arm64.deb pigsty 5.6.0 114.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.6.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.6.0-1.pgdg13+1_amd64.deb pgdg 5.6.0 119.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.6.0-1.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.5.3-1.pgdg13+2_amd64.deb pgdg 5.5.3 113.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.5.3-1.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.5.3-1.pgdg13+1_amd64.deb pgdg 5.5.3 113.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.5.3-1.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.5.3-1PGSTY~trixie_amd64.deb pigsty 5.5.3 113.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.5.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.6.0-1.pgdg13+1_arm64.deb pgdg 5.6.0 115.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.6.0-1.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.5.3-1.pgdg13+2_arm64.deb pgdg 5.5.3 109.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.5.3-1.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.5.3-1.pgdg13+1_arm64.deb pgdg 5.5.3 109.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.5.3-1.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.5.3-1PGSTY~trixie_arm64.deb pigsty 5.5.3 109.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.5.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.6.0-1PGSTY~jammy_amd64.deb pigsty 5.6.0 150.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.6.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.6.0-1PGSTY~jammy_arm64.deb pigsty 5.6.0 147.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.6.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.6.0-1PGSTY~noble_amd64.deb pigsty 5.6.0 123.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.6.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.6.0-1PGSTY~noble_arm64.deb pigsty 5.6.0 121.1KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.6.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.6.0-1.pgdg26.04+1_amd64.deb pgdg 5.6.0 117.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.6.0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.5.3-1.pgdg26.04+2_amd64.deb pgdg 5.5.3 111.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.5.3-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.5.3-1.pgdg26.04+1_amd64.deb pgdg 5.5.3 111.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.5.3-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.5.3-1PGSTY~resolute_amd64.deb pigsty 5.5.3 117.8KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.5.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.6.0-1.pgdg26.04+1_arm64.deb pgdg 5.6.0 113.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.6.0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.5.3-1.pgdg26.04+2_arm64.deb pgdg 5.5.3 108.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.5.3-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.5.3-1.pgdg26.04+1_arm64.deb pgdg 5.5.3 108.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.5.3-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.5.3-1PGSTY~resolute_arm64.deb pigsty 5.5.3 115.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.5.3-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.6.0-1PGDG.rhel8.10.x86_64.rpm pgdg 5.6.0 57.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/mongo_fdw_16-5.6.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-7PGDG.rhel8.10.x86_64.rpm pgdg 5.5.3 55.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/mongo_fdw_16-5.5.3-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-6PGDG.rhel8.10.x86_64.rpm pgdg 5.5.3 55.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/mongo_fdw_16-5.5.3-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-2PGDG.rhel8.x86_64.rpm pgdg 5.5.3 54.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/mongo_fdw_16-5.5.3-2PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.1-1PGDG.rhel8.x86_64.rpm pgdg 5.5.1 74.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/mongo_fdw_16-5.5.1-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.6.0-1PGDG.rhel8.10.aarch64.rpm pgdg 5.6.0 55.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/mongo_fdw_16-5.6.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-7PGDG.rhel8.10.aarch64.rpm pgdg 5.5.3 53.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/mongo_fdw_16-5.5.3-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-6PGDG.rhel8.10.aarch64.rpm pgdg 5.5.3 52.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/mongo_fdw_16-5.5.3-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-2PGDG.rhel8.aarch64.rpm pgdg 5.5.3 52.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/mongo_fdw_16-5.5.3-2PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.1-1PGDG.rhel8.aarch64.rpm pgdg 5.5.1 70.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/mongo_fdw_16-5.5.1-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.6.0-1PGDG.rhel9.9.x86_64.rpm pgdg 5.6.0 55.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/mongo_fdw_16-5.6.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.6.0-1PGDG.rhel9.8.x86_64.rpm pgdg 5.6.0 55.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/mongo_fdw_16-5.6.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.6.0-1PGDG.rhel9.7.x86_64.rpm pgdg 5.6.0 55.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/mongo_fdw_16-5.6.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-7PGDG.rhel9.9.x86_64.rpm pgdg 5.5.3 52.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/mongo_fdw_16-5.5.3-7PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-7PGDG.rhel9.8.x86_64.rpm pgdg 5.5.3 52.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/mongo_fdw_16-5.5.3-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-7PGDG.rhel9.7.x86_64.rpm pgdg 5.5.3 52.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/mongo_fdw_16-5.5.3-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-6PGDG.rhel9.8.x86_64.rpm pgdg 5.5.3 52.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/mongo_fdw_16-5.5.3-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-6PGDG.rhel9.7.x86_64.rpm pgdg 5.5.3 52.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/mongo_fdw_16-5.5.3-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-3PGDG.rhel9.8.x86_64.rpm pgdg 5.5.3 52.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/mongo_fdw_16-5.5.3-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-2PGDG.rhel9.x86_64.rpm pgdg 5.5.3 52.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/mongo_fdw_16-5.5.3-2PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.1-1PGDG.rhel9.x86_64.rpm pgdg 5.5.1 65.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/mongo_fdw_16-5.5.1-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.6.0-1PGDG.rhel9.9.aarch64.rpm pgdg 5.6.0 53.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/mongo_fdw_16-5.6.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.6.0-1PGDG.rhel9.8.aarch64.rpm pgdg 5.6.0 53.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/mongo_fdw_16-5.6.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.6.0-1PGDG.rhel9.7.aarch64.rpm pgdg 5.6.0 53.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/mongo_fdw_16-5.6.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-7PGDG.rhel9.9.aarch64.rpm pgdg 5.5.3 51.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/mongo_fdw_16-5.5.3-7PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-7PGDG.rhel9.8.aarch64.rpm pgdg 5.5.3 51.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/mongo_fdw_16-5.5.3-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-7PGDG.rhel9.7.aarch64.rpm pgdg 5.5.3 51.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/mongo_fdw_16-5.5.3-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-6PGDG.rhel9.8.aarch64.rpm pgdg 5.5.3 51.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/mongo_fdw_16-5.5.3-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-6PGDG.rhel9.7.aarch64.rpm pgdg 5.5.3 51.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/mongo_fdw_16-5.5.3-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-3PGDG.rhel9.8.aarch64.rpm pgdg 5.5.3 50.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/mongo_fdw_16-5.5.3-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-2PGDG.rhel9.aarch64.rpm pgdg 5.5.3 50.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/mongo_fdw_16-5.5.3-2PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.1-1PGDG.rhel9.aarch64.rpm pgdg 5.5.1 63.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/mongo_fdw_16-5.5.1-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.6.0-1PGDG.rhel10.3.x86_64.rpm pgdg 5.6.0 56.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/mongo_fdw_16-5.6.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.6.0-1PGDG.rhel10.2.x86_64.rpm pgdg 5.6.0 56.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/mongo_fdw_16-5.6.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.6.0-1PGDG.rhel10.1.x86_64.rpm pgdg 5.6.0 56.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/mongo_fdw_16-5.6.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-7PGDG.rhel10.3.x86_64.rpm pgdg 5.5.3 53.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/mongo_fdw_16-5.5.3-7PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-7PGDG.rhel10.2.x86_64.rpm pgdg 5.5.3 53.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/mongo_fdw_16-5.5.3-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-7PGDG.rhel10.1.x86_64.rpm pgdg 5.5.3 53.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/mongo_fdw_16-5.5.3-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-6PGDG.rhel10.2.x86_64.rpm pgdg 5.5.3 53.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/mongo_fdw_16-5.5.3-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-6PGDG.rhel10.1.x86_64.rpm pgdg 5.5.3 53.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/mongo_fdw_16-5.5.3-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-3PGDG.rhel10.2.x86_64.rpm pgdg 5.5.3 53.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/mongo_fdw_16-5.5.3-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-2PGDG.rhel10.x86_64.rpm pgdg 5.5.3 53.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/mongo_fdw_16-5.5.3-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.6.0-1PGDG.rhel10.3.aarch64.rpm pgdg 5.6.0 54.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/mongo_fdw_16-5.6.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.6.0-1PGDG.rhel10.2.aarch64.rpm pgdg 5.6.0 54.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/mongo_fdw_16-5.6.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.6.0-1PGDG.rhel10.1.aarch64.rpm pgdg 5.6.0 54.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/mongo_fdw_16-5.6.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-7PGDG.rhel10.3.aarch64.rpm pgdg 5.5.3 52.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/mongo_fdw_16-5.5.3-7PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-7PGDG.rhel10.2.aarch64.rpm pgdg 5.5.3 53.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/mongo_fdw_16-5.5.3-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-7PGDG.rhel10.1.aarch64.rpm pgdg 5.5.3 52.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/mongo_fdw_16-5.5.3-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-6PGDG.rhel10.2.aarch64.rpm pgdg 5.5.3 52.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/mongo_fdw_16-5.5.3-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-6PGDG.rhel10.1.aarch64.rpm pgdg 5.5.3 52.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/mongo_fdw_16-5.5.3-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-3PGDG.rhel10.2.aarch64.rpm pgdg 5.5.3 52.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/mongo_fdw_16-5.5.3-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-2PGDG.rhel10.aarch64.rpm pgdg 5.5.3 52.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/mongo_fdw_16-5.5.3-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.6.0-1PGSTY~bookworm_amd64.deb pigsty 5.6.0 118.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.6.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.6.0-1PGSTY~bookworm_arm64.deb pigsty 5.6.0 114.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.6.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.6.0-1.pgdg13+1_amd64.deb pgdg 5.6.0 119.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.6.0-1.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.5.3-1.pgdg13+2_amd64.deb pgdg 5.5.3 113.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.5.3-1.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.5.3-1.pgdg13+1_amd64.deb pgdg 5.5.3 112.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.5.3-1.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.5.3-1PGSTY~trixie_amd64.deb pigsty 5.5.3 113.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.5.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.6.0-1.pgdg13+1_arm64.deb pgdg 5.6.0 114.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.6.0-1.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.5.3-1.pgdg13+2_arm64.deb pgdg 5.5.3 109.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.5.3-1.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.5.3-1.pgdg13+1_arm64.deb pgdg 5.5.3 109.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.5.3-1.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.5.3-1PGSTY~trixie_arm64.deb pigsty 5.5.3 109.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.5.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.6.0-1PGSTY~jammy_amd64.deb pigsty 5.6.0 149.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.6.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.6.0-1PGSTY~jammy_arm64.deb pigsty 5.6.0 146.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.6.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.6.0-1PGSTY~noble_amd64.deb pigsty 5.6.0 123.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.6.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.6.0-1PGSTY~noble_arm64.deb pigsty 5.6.0 121.1KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.6.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.6.0-1.pgdg26.04+1_amd64.deb pgdg 5.6.0 117.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.6.0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.5.3-1.pgdg26.04+2_amd64.deb pgdg 5.5.3 111.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.5.3-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.5.3-1.pgdg26.04+1_amd64.deb pgdg 5.5.3 111.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.5.3-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.5.3-1PGSTY~resolute_amd64.deb pigsty 5.5.3 117.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.5.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.6.0-1.pgdg26.04+1_arm64.deb pgdg 5.6.0 113.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.6.0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.5.3-1.pgdg26.04+2_arm64.deb pgdg 5.5.3 107.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.5.3-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.5.3-1.pgdg26.04+1_arm64.deb pgdg 5.5.3 107.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.5.3-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.5.3-1PGSTY~resolute_arm64.deb pigsty 5.5.3 115.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.5.3-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.6.0-1PGDG.rhel8.10.x86_64.rpm pgdg 5.6.0 59.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/mongo_fdw_15-5.6.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-7PGDG.rhel8.10.x86_64.rpm pgdg 5.5.3 56.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/mongo_fdw_15-5.5.3-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-6PGDG.rhel8.10.x86_64.rpm pgdg 5.5.3 56.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/mongo_fdw_15-5.5.3-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-2PGDG.rhel8.x86_64.rpm pgdg 5.5.3 56.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/mongo_fdw_15-5.5.3-2PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.1-1PGDG.rhel8.x86_64.rpm pgdg 5.5.1 77.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/mongo_fdw_15-5.5.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.0-1.rhel8.x86_64.rpm pgdg 5.5.0 74.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/mongo_fdw_15-5.5.0-1.rhel8.x86_64.rpm
@ el8.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.4.0-1.rhel8.x86_64.rpm pgdg 5.4.0 74.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/mongo_fdw_15-5.4.0-1.rhel8.x86_64.rpm
@ el8.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.6.0-1PGDG.rhel8.10.aarch64.rpm pgdg 5.6.0 56.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/mongo_fdw_15-5.6.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-7PGDG.rhel8.10.aarch64.rpm pgdg 5.5.3 54.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/mongo_fdw_15-5.5.3-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-6PGDG.rhel8.10.aarch64.rpm pgdg 5.5.3 54.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/mongo_fdw_15-5.5.3-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-2PGDG.rhel8.aarch64.rpm pgdg 5.5.3 53.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/mongo_fdw_15-5.5.3-2PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.1-1PGDG.rhel8.aarch64.rpm pgdg 5.5.1 73.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/mongo_fdw_15-5.5.1-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.6.0-1PGDG.rhel9.9.x86_64.rpm pgdg 5.6.0 58.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/mongo_fdw_15-5.6.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.6.0-1PGDG.rhel9.8.x86_64.rpm pgdg 5.6.0 58.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/mongo_fdw_15-5.6.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.6.0-1PGDG.rhel9.7.x86_64.rpm pgdg 5.6.0 58.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/mongo_fdw_15-5.6.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-7PGDG.rhel9.9.x86_64.rpm pgdg 5.5.3 56.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/mongo_fdw_15-5.5.3-7PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-7PGDG.rhel9.8.x86_64.rpm pgdg 5.5.3 56.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/mongo_fdw_15-5.5.3-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-7PGDG.rhel9.7.x86_64.rpm pgdg 5.5.3 55.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/mongo_fdw_15-5.5.3-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-6PGDG.rhel9.8.x86_64.rpm pgdg 5.5.3 55.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/mongo_fdw_15-5.5.3-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-6PGDG.rhel9.7.x86_64.rpm pgdg 5.5.3 55.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/mongo_fdw_15-5.5.3-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-3PGDG.rhel9.8.x86_64.rpm pgdg 5.5.3 55.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/mongo_fdw_15-5.5.3-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-2PGDG.rhel9.x86_64.rpm pgdg 5.5.3 55.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/mongo_fdw_15-5.5.3-2PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.1-1PGDG.rhel9.x86_64.rpm pgdg 5.5.1 79.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/mongo_fdw_15-5.5.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.0-1.rhel9.x86_64.rpm pgdg 5.5.0 75.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/mongo_fdw_15-5.5.0-1.rhel9.x86_64.rpm
@ el9.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.4.0-1.rhel9.x86_64.rpm pgdg 5.4.0 76.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/mongo_fdw_15-5.4.0-1.rhel9.x86_64.rpm
@ el9.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.6.0-1PGDG.rhel9.9.aarch64.rpm pgdg 5.6.0 56.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/mongo_fdw_15-5.6.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.6.0-1PGDG.rhel9.8.aarch64.rpm pgdg 5.6.0 56.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/mongo_fdw_15-5.6.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.6.0-1PGDG.rhel9.7.aarch64.rpm pgdg 5.6.0 56.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/mongo_fdw_15-5.6.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-7PGDG.rhel9.9.aarch64.rpm pgdg 5.5.3 53.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/mongo_fdw_15-5.5.3-7PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-7PGDG.rhel9.8.aarch64.rpm pgdg 5.5.3 54.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/mongo_fdw_15-5.5.3-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-7PGDG.rhel9.7.aarch64.rpm pgdg 5.5.3 54.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/mongo_fdw_15-5.5.3-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-6PGDG.rhel9.8.aarch64.rpm pgdg 5.5.3 53.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/mongo_fdw_15-5.5.3-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-6PGDG.rhel9.7.aarch64.rpm pgdg 5.5.3 53.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/mongo_fdw_15-5.5.3-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-3PGDG.rhel9.8.aarch64.rpm pgdg 5.5.3 53.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/mongo_fdw_15-5.5.3-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-2PGDG.rhel9.aarch64.rpm pgdg 5.5.3 53.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/mongo_fdw_15-5.5.3-2PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.1-1PGDG.rhel9.aarch64.rpm pgdg 5.5.1 75.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/mongo_fdw_15-5.5.1-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.6.0-1PGDG.rhel10.3.x86_64.rpm pgdg 5.6.0 59.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/mongo_fdw_15-5.6.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.6.0-1PGDG.rhel10.2.x86_64.rpm pgdg 5.6.0 59.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/mongo_fdw_15-5.6.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.6.0-1PGDG.rhel10.1.x86_64.rpm pgdg 5.6.0 59.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/mongo_fdw_15-5.6.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-7PGDG.rhel10.3.x86_64.rpm pgdg 5.5.3 57.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/mongo_fdw_15-5.5.3-7PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-7PGDG.rhel10.2.x86_64.rpm pgdg 5.5.3 57.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/mongo_fdw_15-5.5.3-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-7PGDG.rhel10.1.x86_64.rpm pgdg 5.5.3 57.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/mongo_fdw_15-5.5.3-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-6PGDG.rhel10.2.x86_64.rpm pgdg 5.5.3 56.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/mongo_fdw_15-5.5.3-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-6PGDG.rhel10.1.x86_64.rpm pgdg 5.5.3 56.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/mongo_fdw_15-5.5.3-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-3PGDG.rhel10.2.x86_64.rpm pgdg 5.5.3 56.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/mongo_fdw_15-5.5.3-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-2PGDG.rhel10.x86_64.rpm pgdg 5.5.3 56.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/mongo_fdw_15-5.5.3-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.6.0-1PGDG.rhel10.3.aarch64.rpm pgdg 5.6.0 57.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/mongo_fdw_15-5.6.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.6.0-1PGDG.rhel10.2.aarch64.rpm pgdg 5.6.0 57.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/mongo_fdw_15-5.6.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.6.0-1PGDG.rhel10.1.aarch64.rpm pgdg 5.6.0 57.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/mongo_fdw_15-5.6.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-7PGDG.rhel10.3.aarch64.rpm pgdg 5.5.3 54.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/mongo_fdw_15-5.5.3-7PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-7PGDG.rhel10.2.aarch64.rpm pgdg 5.5.3 54.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/mongo_fdw_15-5.5.3-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-7PGDG.rhel10.1.aarch64.rpm pgdg 5.5.3 54.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/mongo_fdw_15-5.5.3-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-6PGDG.rhel10.2.aarch64.rpm pgdg 5.5.3 54.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/mongo_fdw_15-5.5.3-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-6PGDG.rhel10.1.aarch64.rpm pgdg 5.5.3 54.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/mongo_fdw_15-5.5.3-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-3PGDG.rhel10.2.aarch64.rpm pgdg 5.5.3 54.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/mongo_fdw_15-5.5.3-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-2PGDG.rhel10.aarch64.rpm pgdg 5.5.3 54.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/mongo_fdw_15-5.5.3-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.6.0-1PGSTY~bookworm_amd64.deb pigsty 5.6.0 119.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.6.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.6.0-1PGSTY~bookworm_arm64.deb pigsty 5.6.0 115.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.6.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.6.0-1.pgdg13+1_amd64.deb pgdg 5.6.0 120.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.6.0-1.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.5.3-1.pgdg13+2_amd64.deb pgdg 5.5.3 113.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.5.3-1.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.5.3-1.pgdg13+1_amd64.deb pgdg 5.5.3 113.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.5.3-1.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.5.3-1PGSTY~trixie_amd64.deb pigsty 5.5.3 114.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.5.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.6.0-1.pgdg13+1_arm64.deb pgdg 5.6.0 115.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.6.0-1.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.5.3-1.pgdg13+2_arm64.deb pgdg 5.5.3 110.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.5.3-1.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.5.3-1.pgdg13+1_arm64.deb pgdg 5.5.3 110.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.5.3-1.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.5.3-1PGSTY~trixie_arm64.deb pigsty 5.5.3 110.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.5.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.6.0-1PGSTY~jammy_amd64.deb pigsty 5.6.0 151.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.6.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.6.0-1PGSTY~jammy_arm64.deb pigsty 5.6.0 148.6KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.6.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.6.0-1PGSTY~noble_amd64.deb pigsty 5.6.0 124.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.6.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.6.0-1PGSTY~noble_arm64.deb pigsty 5.6.0 123.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.6.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.6.0-1.pgdg26.04+1_amd64.deb pgdg 5.6.0 119.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.6.0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.5.3-1.pgdg26.04+2_amd64.deb pgdg 5.5.3 113.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.5.3-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.5.3-1.pgdg26.04+1_amd64.deb pgdg 5.5.3 113.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.5.3-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.5.3-1PGSTY~resolute_amd64.deb pigsty 5.5.3 119.1KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.5.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.6.0-1.pgdg26.04+1_arm64.deb pgdg 5.6.0 115.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.6.0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.5.3-1.pgdg26.04+2_arm64.deb pgdg 5.5.3 109.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.5.3-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.5.3-1.pgdg26.04+1_arm64.deb pgdg 5.5.3 109.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.5.3-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.5.3-1PGSTY~resolute_arm64.deb pigsty 5.5.3 117.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.5.3-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `mongo_fdw` 扩展的 RPM / DEB 包：

```bash
pig build pkg mongo_fdw         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `mongo_fdw` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install mongo_fdw
```

```bash {tab="pig" value="pig"}
pig ext install -y mongo_fdw -v 19  # PG 19
pig ext install -y mongo_fdw -v 18  # PG 18
pig ext install -y mongo_fdw -v 17  # PG 17
pig ext install -y mongo_fdw -v 16  # PG 16
pig ext install -y mongo_fdw -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y mongo_fdw_19       # PG 19
dnf install -y mongo_fdw_18       # PG 18
dnf install -y mongo_fdw_17       # PG 17
dnf install -y mongo_fdw_16       # PG 16
dnf install -y mongo_fdw_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-mongo-fdw   # PG 19
apt install -y postgresql-18-mongo-fdw   # PG 18
apt install -y postgresql-17-mongo-fdw   # PG 17
apt install -y postgresql-16-mongo-fdw   # PG 16
apt install -y postgresql-15-mongo-fdw   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "mongo_fdw";
```

## 用法

来源：

- [Official source](https://github.com/EnterpriseDB/mongo_fdw/blob/REL-5_6_0/README.md)
- [Official source](https://github.com/EnterpriseDB/mongo_fdw/blob/REL-5_6_0/mongo_fdw.control)
- [Official source](https://github.com/EnterpriseDB/mongo_fdw/blob/REL-5_6_0/mongo_fdw--1.1.sql)
- [Official source](https://github.com/EnterpriseDB/mongo_fdw/releases/tag/REL-5_6_0)

`mongo_fdw` 5.6.0 在 PostgreSQL 14–19 中读写 MongoDB 集合，SQL/control 版本仍为 1.1。安装匹配的 MongoDB 客户端库后，以超级用户创建扩展，无需共享预加载。

### 映射集合

对于已有集合，配置拥有预期远端权限的账户：

```sql
CREATE EXTENSION mongo_fdw;
CREATE SERVER mongo_server FOREIGN DATA WRAPPER mongo_fdw
  OPTIONS (address '127.0.0.1', port '27017');
CREATE USER MAPPING FOR CURRENT_USER SERVER mongo_server
  OPTIONS (username 'mongo_user', password 'replace_with_remote_password');
CREATE FOREIGN TABLE warehouse (
  _id name, warehouse_id integer, warehouse_name text
) SERVER mongo_server OPTIONS (database 'mydb', collection 'warehouse');
SELECT warehouse_id, warehouse_name FROM warehouse;
```

外部表第一列必须是 `name` 类型的 `_id`。让 MongoDB 生成有效标识，不要编造过短的 ObjectId 字符串。列类型必须与 BSON 表示匹配。使用 `INSERT`、`UPDATE`、`DELETE` 前确认远端权限和标识映射；远端写入不能替代分布式事务协议。

### 连接与计划

服务器选项包括 `authentication_database`、`replica_set`、`read_preference` 和 TLS 证书设置。限制用户映射凭据的访问，并验证远端证书。外部表通过 `database`、`collection` 选择数据。该 FDW 不实现 `IMPORT FOREIGN SCHEMA`。

连接、聚合、排序和行数限制下推由服务器、表选项及会话 GUC 控制。`mongo_fdw.log_remote_query` 有助于诊断下推查询。BSON 文本要求 UTF8；嵌套字段或含大写字母的字段需要引号。不支持以美元符号开头或在点号后包含美元符号的字段名。

### 变化与升级检查

5.6.0 修复 URI 选项注入及过短标识的越界读取。游标失败现在会报错，不再静默返回空结果。BSON 浮点数转换为整数时四舍五入到最近整数，非有限值和越界输入会报错。应测试曾依赖截断行为或隐藏错误的应用。

聚合下推可能绕过上述整数输入检查，使远端聚合保留非有限值。需要本地验证时，将 `mongo_fdw.enable_aggregate_pushdown` 设为 `false`。安装新二进制并重连会话，SQL 版本保持 1.1。升级后用有代表性的远端数据核对行数、标识与执行计划。
