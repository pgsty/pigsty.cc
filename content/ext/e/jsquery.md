---
title: "jsquery"
linkTitle: "jsquery"
description: "用于内省 JSONB 数据类型的查询类型"
weight: 2770
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/postgrespro/jsquery">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">postgrespro/jsquery</div>
    <div class="ext-card__desc">https://github.com/postgrespro/jsquery</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/jsquery-1.2-f43eabd.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">jsquery-1.2-f43eabd.tar.gz</div>
    <div class="ext-card__desc">jsquery-1.2-f43eabd.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`jsquery`**](/ext/e/jsquery) | `1.2` | <a class="ext-badge ext-badge--cate feat" href="/ext/cate/feat">FEAT</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2770  | [**`jsquery`**](/ext/e/jsquery) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`pgbson`](/ext/e/pgbson) [`pgjq`](/ext/e/pgjq) [`pg_jsonschema`](/ext/e/pg_jsonschema) [`jsonschema`](/ext/e/jsonschema) [`pg_projection`](/ext/e/pg_projection) [`documentdb`](/ext/e/documentdb) [`mongo_fdw`](/ext/e/mongo_fdw) [`jsonb_plperl`](/ext/e/jsonb_plperl) [`jsonb_plpython3u`](/ext/e/jsonb_plpython3u) [`jsonb_plperlu`](/ext/e/jsonb_plperlu) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#feat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.2` | {{< pgvers "19,18,17,16,15" >}} | `jsquery` | - |
| [**RPM**](/ext/rpm#feat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.2` | {{< pgvers "19,18,17,16,15" >}} | `jsquery_$v` | - |
| [**DEB**](/ext/deb#feat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.2` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-jsquery` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 1.2 2 | AVAIL PGDG 1.2 2 | AVAIL PGDG 1.2 2 | AVAIL PGDG 1.2 2 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 1.2 2 | AVAIL PGDG 1.2 2 | AVAIL PGDG 1.2 2 | AVAIL PGDG 1.2 2 |
| el9.x86_64 | AVAIL PIGSTY 1.2 1 | AVAIL PGDG 1.2 5 | AVAIL PGDG 1.2 5 | AVAIL PGDG 1.2 5 | AVAIL PGDG 1.2 5 |
| el9.aarch64 | AVAIL PIGSTY 1.2 1 | AVAIL PGDG 1.2 5 | AVAIL PGDG 1.2 5 | AVAIL PGDG 1.2 5 | AVAIL PGDG 1.2 5 |
| el10.x86_64 | AVAIL PIGSTY 1.2 1 | AVAIL PGDG 1.2 5 | AVAIL PGDG 1.2 5 | AVAIL PGDG 1.2 5 | AVAIL PGDG 1.2 5 |
| el10.aarch64 | AVAIL PIGSTY 1.2 1 | AVAIL PGDG 1.2 5 | AVAIL PGDG 1.2 5 | AVAIL PGDG 1.2 5 | AVAIL PGDG 1.2 5 |
| d12.x86_64 | AVAIL PGDG 1.2 1 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 |
| d12.aarch64 | AVAIL PGDG 1.2 1 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 |
| d13.x86_64 | AVAIL PGDG 1.2 1 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 |
| d13.aarch64 | AVAIL PGDG 1.2 1 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 |
| u22.x86_64 | AVAIL PGDG 1.2 1 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 |
| u22.aarch64 | AVAIL PGDG 1.2 1 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 |
| u24.x86_64 | AVAIL PGDG 1.2 1 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 |
| u24.aarch64 | AVAIL PGDG 1.2 1 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 |
| u26.x86_64 | AVAIL PGDG 1.2 1 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 |
| u26.aarch64 | AVAIL PGDG 1.2 1 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 |
@ el9.x86_64 19 jsquery_19 jsquery_19-1.2-1PGSTY.el9.x86_64.rpm pigsty 1.2 126.3KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/jsquery_19-1.2-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 jsquery_19 jsquery_19-1.2-1PGSTY.el9.aarch64.rpm pigsty 1.2 124.8KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/jsquery_19-1.2-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 jsquery_19 jsquery_19-1.2-1PGSTY.el10.x86_64.rpm pigsty 1.2 127.4KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/jsquery_19-1.2-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 jsquery_19 jsquery_19-1.2-1PGSTY.el10.aarch64.rpm pigsty 1.2 125.8KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/jsquery_19-1.2-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-jsquery postgresql-19-jsquery_1.2-4.pgdg12+1_amd64.deb pgdg 1.2 118.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-19-jsquery_1.2-4.pgdg12+1_amd64.deb
@ d12.aarch64 19 postgresql-19-jsquery postgresql-19-jsquery_1.2-4.pgdg12+1_arm64.deb pgdg 1.2 115.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-19-jsquery_1.2-4.pgdg12+1_arm64.deb
@ d13.x86_64 19 postgresql-19-jsquery postgresql-19-jsquery_1.2-4.pgdg13+1_amd64.deb pgdg 1.2 118.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-19-jsquery_1.2-4.pgdg13+1_amd64.deb
@ d13.aarch64 19 postgresql-19-jsquery postgresql-19-jsquery_1.2-4.pgdg13+1_arm64.deb pgdg 1.2 115.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-19-jsquery_1.2-4.pgdg13+1_arm64.deb
@ u22.x86_64 19 postgresql-19-jsquery postgresql-19-jsquery_1.2-4.pgdg22.04+1_amd64.deb pgdg 1.2 118.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-19-jsquery_1.2-4.pgdg22.04+1_amd64.deb
@ u22.aarch64 19 postgresql-19-jsquery postgresql-19-jsquery_1.2-4.pgdg22.04+1_arm64.deb pgdg 1.2 115.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-19-jsquery_1.2-4.pgdg22.04+1_arm64.deb
@ u24.x86_64 19 postgresql-19-jsquery postgresql-19-jsquery_1.2-4.pgdg24.04+1_amd64.deb pgdg 1.2 117.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-19-jsquery_1.2-4.pgdg24.04+1_amd64.deb
@ u24.aarch64 19 postgresql-19-jsquery postgresql-19-jsquery_1.2-4.pgdg24.04+1_arm64.deb pgdg 1.2 115.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-19-jsquery_1.2-4.pgdg24.04+1_arm64.deb
@ u26.x86_64 19 postgresql-19-jsquery postgresql-19-jsquery_1.2-4.pgdg26.04+1_amd64.deb pgdg 1.2 116.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-19-jsquery_1.2-4.pgdg26.04+1_amd64.deb
@ u26.aarch64 19 postgresql-19-jsquery postgresql-19-jsquery_1.2-4.pgdg26.04+1_arm64.deb pgdg 1.2 113.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-19-jsquery_1.2-4.pgdg26.04+1_arm64.deb
@ el8.x86_64 18 jsquery_18 jsquery_18-1.2-10PGDG.rhel8.10.x86_64.rpm pgdg 1.2 50.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/jsquery_18-1.2-10PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 jsquery_18 jsquery_18-1.2-4PGDG.rhel8.x86_64.rpm pgdg 1.2 49.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/jsquery_18-1.2-4PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 jsquery_18 jsquery_18-1.2-10PGDG.rhel8.10.aarch64.rpm pgdg 1.2 47.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/jsquery_18-1.2-10PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 jsquery_18 jsquery_18-1.2-4PGDG.rhel8.aarch64.rpm pgdg 1.2 46.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/jsquery_18-1.2-4PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 jsquery_18 jsquery_18-1.2-10PGDG.rhel9.9.x86_64.rpm pgdg 1.2 49.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/jsquery_18-1.2-10PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 jsquery_18 jsquery_18-1.2-10PGDG.rhel9.8.x86_64.rpm pgdg 1.2 49.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/jsquery_18-1.2-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 jsquery_18 jsquery_18-1.2-10PGDG.rhel9.7.x86_64.rpm pgdg 1.2 49.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/jsquery_18-1.2-10PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 jsquery_18 jsquery_18-1.2-6PGDG.rhel9.8.x86_64.rpm pgdg 1.2 48.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/jsquery_18-1.2-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 jsquery_18 jsquery_18-1.2-4PGDG.rhel9.x86_64.rpm pgdg 1.2 48.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/jsquery_18-1.2-4PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 jsquery_18 jsquery_18-1.2-10PGDG.rhel9.9.aarch64.rpm pgdg 1.2 48.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/jsquery_18-1.2-10PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 jsquery_18 jsquery_18-1.2-10PGDG.rhel9.8.aarch64.rpm pgdg 1.2 48.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/jsquery_18-1.2-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 jsquery_18 jsquery_18-1.2-10PGDG.rhel9.7.aarch64.rpm pgdg 1.2 48.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/jsquery_18-1.2-10PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 jsquery_18 jsquery_18-1.2-6PGDG.rhel9.8.aarch64.rpm pgdg 1.2 47.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/jsquery_18-1.2-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 jsquery_18 jsquery_18-1.2-4PGDG.rhel9.aarch64.rpm pgdg 1.2 47.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/jsquery_18-1.2-4PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 jsquery_18 jsquery_18-1.2-10PGDG.rhel10.3.x86_64.rpm pgdg 1.2 50.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/jsquery_18-1.2-10PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 jsquery_18 jsquery_18-1.2-10PGDG.rhel10.2.x86_64.rpm pgdg 1.2 50.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/jsquery_18-1.2-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 jsquery_18 jsquery_18-1.2-10PGDG.rhel10.1.x86_64.rpm pgdg 1.2 50.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/jsquery_18-1.2-10PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 jsquery_18 jsquery_18-1.2-6PGDG.rhel10.2.x86_64.rpm pgdg 1.2 49.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/jsquery_18-1.2-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 jsquery_18 jsquery_18-1.2-4PGDG.rhel10.x86_64.rpm pgdg 1.2 50.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/jsquery_18-1.2-4PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 jsquery_18 jsquery_18-1.2-10PGDG.rhel10.3.aarch64.rpm pgdg 1.2 49.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/jsquery_18-1.2-10PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 jsquery_18 jsquery_18-1.2-10PGDG.rhel10.2.aarch64.rpm pgdg 1.2 49.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/jsquery_18-1.2-10PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 jsquery_18 jsquery_18-1.2-10PGDG.rhel10.1.aarch64.rpm pgdg 1.2 49.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/jsquery_18-1.2-10PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 jsquery_18 jsquery_18-1.2-6PGDG.rhel10.2.aarch64.rpm pgdg 1.2 48.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/jsquery_18-1.2-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 jsquery_18 jsquery_18-1.2-4PGDG.rhel10.aarch64.rpm pgdg 1.2 48.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/jsquery_18-1.2-4PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-4.pgdg12+1_amd64.deb pgdg 1.2 118.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-4.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg12+2_amd64.deb pgdg 1.2 123.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg12+1_amd64.deb pgdg 1.2 123.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-4.pgdg12+1_arm64.deb pgdg 1.2 115.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-4.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg12+2_arm64.deb pgdg 1.2 120.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg12+1_arm64.deb pgdg 1.2 120.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-4.pgdg13+1_amd64.deb pgdg 1.2 118.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-4.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg13+2_amd64.deb pgdg 1.2 123.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg13+1_amd64.deb pgdg 1.2 123.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-4.pgdg13+1_arm64.deb pgdg 1.2 115.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-4.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg13+2_arm64.deb pgdg 1.2 120.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg13+1_arm64.deb pgdg 1.2 120.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-4.pgdg22.04+1_amd64.deb pgdg 1.2 118.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-4.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg22.04+2_amd64.deb pgdg 1.2 123.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg22.04+1_amd64.deb pgdg 1.2 123.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-4.pgdg22.04+1_arm64.deb pgdg 1.2 115.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-4.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg22.04+2_arm64.deb pgdg 1.2 120.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg22.04+1_arm64.deb pgdg 1.2 120.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-4.pgdg24.04+1_amd64.deb pgdg 1.2 117.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-4.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg24.04+2_amd64.deb pgdg 1.2 122.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg24.04+1_amd64.deb pgdg 1.2 122.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-4.pgdg24.04+1_arm64.deb pgdg 1.2 115.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-4.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg24.04+2_arm64.deb pgdg 1.2 119.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg24.04+1_arm64.deb pgdg 1.2 119.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-4.pgdg26.04+1_amd64.deb pgdg 1.2 116.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-4.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg26.04+2_amd64.deb pgdg 1.2 121.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg26.04+1_amd64.deb pgdg 1.2 121.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-4.pgdg26.04+1_arm64.deb pgdg 1.2 113.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-4.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg26.04+2_arm64.deb pgdg 1.2 118.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg26.04+1_arm64.deb pgdg 1.2 118.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 jsquery_17 jsquery_17-1.2-10PGDG.rhel8.10.x86_64.rpm pgdg 1.2 50.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/jsquery_17-1.2-10PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 jsquery_17 jsquery_17-1.2-2PGDG.rhel8.x86_64.rpm pgdg 1.2 49.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/jsquery_17-1.2-2PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 jsquery_17 jsquery_17-1.2-10PGDG.rhel8.10.aarch64.rpm pgdg 1.2 47.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/jsquery_17-1.2-10PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 jsquery_17 jsquery_17-1.2-2PGDG.rhel8.aarch64.rpm pgdg 1.2 46.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/jsquery_17-1.2-2PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 jsquery_17 jsquery_17-1.2-10PGDG.rhel9.9.x86_64.rpm pgdg 1.2 49.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/jsquery_17-1.2-10PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 jsquery_17 jsquery_17-1.2-10PGDG.rhel9.8.x86_64.rpm pgdg 1.2 49.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/jsquery_17-1.2-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 jsquery_17 jsquery_17-1.2-10PGDG.rhel9.7.x86_64.rpm pgdg 1.2 49.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/jsquery_17-1.2-10PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 jsquery_17 jsquery_17-1.2-6PGDG.rhel9.8.x86_64.rpm pgdg 1.2 48.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/jsquery_17-1.2-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 jsquery_17 jsquery_17-1.2-2PGDG.rhel9.x86_64.rpm pgdg 1.2 48.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/jsquery_17-1.2-2PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 jsquery_17 jsquery_17-1.2-10PGDG.rhel9.9.aarch64.rpm pgdg 1.2 48.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/jsquery_17-1.2-10PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 jsquery_17 jsquery_17-1.2-10PGDG.rhel9.8.aarch64.rpm pgdg 1.2 48.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/jsquery_17-1.2-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 jsquery_17 jsquery_17-1.2-10PGDG.rhel9.7.aarch64.rpm pgdg 1.2 48.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/jsquery_17-1.2-10PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 jsquery_17 jsquery_17-1.2-6PGDG.rhel9.8.aarch64.rpm pgdg 1.2 47.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/jsquery_17-1.2-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 jsquery_17 jsquery_17-1.2-2PGDG.rhel9.aarch64.rpm pgdg 1.2 47.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/jsquery_17-1.2-2PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 jsquery_17 jsquery_17-1.2-10PGDG.rhel10.3.x86_64.rpm pgdg 1.2 50.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/jsquery_17-1.2-10PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 jsquery_17 jsquery_17-1.2-10PGDG.rhel10.2.x86_64.rpm pgdg 1.2 50.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/jsquery_17-1.2-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 jsquery_17 jsquery_17-1.2-10PGDG.rhel10.1.x86_64.rpm pgdg 1.2 50.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/jsquery_17-1.2-10PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 jsquery_17 jsquery_17-1.2-6PGDG.rhel10.2.x86_64.rpm pgdg 1.2 49.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/jsquery_17-1.2-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 jsquery_17 jsquery_17-1.2-4PGDG.rhel10.x86_64.rpm pgdg 1.2 50.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/jsquery_17-1.2-4PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 jsquery_17 jsquery_17-1.2-10PGDG.rhel10.3.aarch64.rpm pgdg 1.2 49.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/jsquery_17-1.2-10PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 jsquery_17 jsquery_17-1.2-10PGDG.rhel10.2.aarch64.rpm pgdg 1.2 49.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/jsquery_17-1.2-10PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 jsquery_17 jsquery_17-1.2-10PGDG.rhel10.1.aarch64.rpm pgdg 1.2 49.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/jsquery_17-1.2-10PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 jsquery_17 jsquery_17-1.2-6PGDG.rhel10.2.aarch64.rpm pgdg 1.2 48.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/jsquery_17-1.2-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 jsquery_17 jsquery_17-1.2-4PGDG.rhel10.aarch64.rpm pgdg 1.2 48.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/jsquery_17-1.2-4PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-4.pgdg12+1_amd64.deb pgdg 1.2 118.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-4.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg12+2_amd64.deb pgdg 1.2 123.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg12+1_amd64.deb pgdg 1.2 123.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-4.pgdg12+1_arm64.deb pgdg 1.2 115.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-4.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg12+2_arm64.deb pgdg 1.2 120.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg12+1_arm64.deb pgdg 1.2 120.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-4.pgdg13+1_amd64.deb pgdg 1.2 118.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-4.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg13+2_amd64.deb pgdg 1.2 123.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg13+1_amd64.deb pgdg 1.2 123.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-4.pgdg13+1_arm64.deb pgdg 1.2 115.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-4.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg13+2_arm64.deb pgdg 1.2 120.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg13+1_arm64.deb pgdg 1.2 120.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-4.pgdg22.04+1_amd64.deb pgdg 1.2 125.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-4.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg22.04+2_amd64.deb pgdg 1.2 131.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg22.04+1_amd64.deb pgdg 1.2 130.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-4.pgdg22.04+1_arm64.deb pgdg 1.2 122.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-4.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg22.04+2_arm64.deb pgdg 1.2 128.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg22.04+1_arm64.deb pgdg 1.2 127.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-4.pgdg24.04+1_amd64.deb pgdg 1.2 117.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-4.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg24.04+2_amd64.deb pgdg 1.2 122.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg24.04+1_amd64.deb pgdg 1.2 122.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-4.pgdg24.04+1_arm64.deb pgdg 1.2 115.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-4.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg24.04+2_arm64.deb pgdg 1.2 119.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg24.04+1_arm64.deb pgdg 1.2 119.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-4.pgdg26.04+1_amd64.deb pgdg 1.2 116.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-4.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg26.04+2_amd64.deb pgdg 1.2 121.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg26.04+1_amd64.deb pgdg 1.2 121.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-4.pgdg26.04+1_arm64.deb pgdg 1.2 113.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-4.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg26.04+2_arm64.deb pgdg 1.2 118.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg26.04+1_arm64.deb pgdg 1.2 118.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 jsquery_16 jsquery_16-1.2-10PGDG.rhel8.10.x86_64.rpm pgdg 1.2 50.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/jsquery_16-1.2-10PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 jsquery_16 jsquery_16-1.2-1PGDG.rhel8.x86_64.rpm pgdg 1.2 49.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/jsquery_16-1.2-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 jsquery_16 jsquery_16-1.2-10PGDG.rhel8.10.aarch64.rpm pgdg 1.2 47.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/jsquery_16-1.2-10PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 jsquery_16 jsquery_16-1.2-1PGDG.rhel8.aarch64.rpm pgdg 1.2 46.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/jsquery_16-1.2-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 jsquery_16 jsquery_16-1.2-10PGDG.rhel9.9.x86_64.rpm pgdg 1.2 49.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/jsquery_16-1.2-10PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 jsquery_16 jsquery_16-1.2-10PGDG.rhel9.8.x86_64.rpm pgdg 1.2 49.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/jsquery_16-1.2-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 jsquery_16 jsquery_16-1.2-10PGDG.rhel9.7.x86_64.rpm pgdg 1.2 49.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/jsquery_16-1.2-10PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 jsquery_16 jsquery_16-1.2-6PGDG.rhel9.8.x86_64.rpm pgdg 1.2 48.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/jsquery_16-1.2-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 jsquery_16 jsquery_16-1.2-1PGDG.rhel9.x86_64.rpm pgdg 1.2 48.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/jsquery_16-1.2-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 jsquery_16 jsquery_16-1.2-10PGDG.rhel9.9.aarch64.rpm pgdg 1.2 48.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/jsquery_16-1.2-10PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 jsquery_16 jsquery_16-1.2-10PGDG.rhel9.8.aarch64.rpm pgdg 1.2 48.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/jsquery_16-1.2-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 jsquery_16 jsquery_16-1.2-10PGDG.rhel9.7.aarch64.rpm pgdg 1.2 48.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/jsquery_16-1.2-10PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 jsquery_16 jsquery_16-1.2-6PGDG.rhel9.8.aarch64.rpm pgdg 1.2 47.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/jsquery_16-1.2-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 jsquery_16 jsquery_16-1.2-1PGDG.rhel9.aarch64.rpm pgdg 1.2 47.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/jsquery_16-1.2-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 jsquery_16 jsquery_16-1.2-10PGDG.rhel10.3.x86_64.rpm pgdg 1.2 50.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/jsquery_16-1.2-10PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 jsquery_16 jsquery_16-1.2-10PGDG.rhel10.2.x86_64.rpm pgdg 1.2 50.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/jsquery_16-1.2-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 jsquery_16 jsquery_16-1.2-10PGDG.rhel10.1.x86_64.rpm pgdg 1.2 50.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/jsquery_16-1.2-10PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 jsquery_16 jsquery_16-1.2-6PGDG.rhel10.2.x86_64.rpm pgdg 1.2 49.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/jsquery_16-1.2-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 jsquery_16 jsquery_16-1.2-4PGDG.rhel10.x86_64.rpm pgdg 1.2 49.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/jsquery_16-1.2-4PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 jsquery_16 jsquery_16-1.2-10PGDG.rhel10.3.aarch64.rpm pgdg 1.2 49.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/jsquery_16-1.2-10PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 jsquery_16 jsquery_16-1.2-10PGDG.rhel10.2.aarch64.rpm pgdg 1.2 49.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/jsquery_16-1.2-10PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 jsquery_16 jsquery_16-1.2-10PGDG.rhel10.1.aarch64.rpm pgdg 1.2 49.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/jsquery_16-1.2-10PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 jsquery_16 jsquery_16-1.2-6PGDG.rhel10.2.aarch64.rpm pgdg 1.2 48.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/jsquery_16-1.2-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 jsquery_16 jsquery_16-1.2-4PGDG.rhel10.aarch64.rpm pgdg 1.2 48.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/jsquery_16-1.2-4PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-4.pgdg12+1_amd64.deb pgdg 1.2 118.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-4.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg12+2_amd64.deb pgdg 1.2 123.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg12+1_amd64.deb pgdg 1.2 122.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-4.pgdg12+1_arm64.deb pgdg 1.2 115.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-4.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg12+2_arm64.deb pgdg 1.2 120.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg12+1_arm64.deb pgdg 1.2 119.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-4.pgdg13+1_amd64.deb pgdg 1.2 118.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-4.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg13+2_amd64.deb pgdg 1.2 123.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg13+1_amd64.deb pgdg 1.2 123.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-4.pgdg13+1_arm64.deb pgdg 1.2 115.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-4.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg13+2_arm64.deb pgdg 1.2 120.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg13+1_arm64.deb pgdg 1.2 120.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-4.pgdg22.04+1_amd64.deb pgdg 1.2 125.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-4.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg22.04+2_amd64.deb pgdg 1.2 130.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg22.04+1_amd64.deb pgdg 1.2 130.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-4.pgdg22.04+1_arm64.deb pgdg 1.2 122.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-4.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg22.04+2_arm64.deb pgdg 1.2 127.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg22.04+1_arm64.deb pgdg 1.2 127.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-4.pgdg24.04+1_amd64.deb pgdg 1.2 117.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-4.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg24.04+2_amd64.deb pgdg 1.2 122.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg24.04+1_amd64.deb pgdg 1.2 122.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-4.pgdg24.04+1_arm64.deb pgdg 1.2 114.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-4.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg24.04+2_arm64.deb pgdg 1.2 119.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg24.04+1_arm64.deb pgdg 1.2 119.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-4.pgdg26.04+1_amd64.deb pgdg 1.2 116.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-4.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg26.04+2_amd64.deb pgdg 1.2 121.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg26.04+1_amd64.deb pgdg 1.2 121.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-4.pgdg26.04+1_arm64.deb pgdg 1.2 112.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-4.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg26.04+2_arm64.deb pgdg 1.2 117.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg26.04+1_arm64.deb pgdg 1.2 118.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 jsquery_15 jsquery_15-1.2-10PGDG.rhel8.10.x86_64.rpm pgdg 1.2 51.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/jsquery_15-1.2-10PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 jsquery_15 jsquery_15-1.2-1PGDG.rhel8.x86_64.rpm pgdg 1.2 50.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/jsquery_15-1.2-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 15 jsquery_15 jsquery_15-1.2-10PGDG.rhel8.10.aarch64.rpm pgdg 1.2 48.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/jsquery_15-1.2-10PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 jsquery_15 jsquery_15-1.2-1PGDG.rhel8.aarch64.rpm pgdg 1.2 47.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/jsquery_15-1.2-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 15 jsquery_15 jsquery_15-1.2-10PGDG.rhel9.9.x86_64.rpm pgdg 1.2 52.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/jsquery_15-1.2-10PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 jsquery_15 jsquery_15-1.2-10PGDG.rhel9.8.x86_64.rpm pgdg 1.2 52.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/jsquery_15-1.2-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 jsquery_15 jsquery_15-1.2-10PGDG.rhel9.7.x86_64.rpm pgdg 1.2 52.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/jsquery_15-1.2-10PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 jsquery_15 jsquery_15-1.2-6PGDG.rhel9.8.x86_64.rpm pgdg 1.2 51.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/jsquery_15-1.2-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 jsquery_15 jsquery_15-1.2-1PGDG.rhel9.x86_64.rpm pgdg 1.2 51.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/jsquery_15-1.2-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 15 jsquery_15 jsquery_15-1.2-10PGDG.rhel9.9.aarch64.rpm pgdg 1.2 50.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/jsquery_15-1.2-10PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 jsquery_15 jsquery_15-1.2-10PGDG.rhel9.8.aarch64.rpm pgdg 1.2 50.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/jsquery_15-1.2-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 jsquery_15 jsquery_15-1.2-10PGDG.rhel9.7.aarch64.rpm pgdg 1.2 50.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/jsquery_15-1.2-10PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 jsquery_15 jsquery_15-1.2-6PGDG.rhel9.8.aarch64.rpm pgdg 1.2 50.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/jsquery_15-1.2-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 jsquery_15 jsquery_15-1.2-1PGDG.rhel9.aarch64.rpm pgdg 1.2 49.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/jsquery_15-1.2-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 15 jsquery_15 jsquery_15-1.2-10PGDG.rhel10.3.x86_64.rpm pgdg 1.2 53.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/jsquery_15-1.2-10PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 jsquery_15 jsquery_15-1.2-10PGDG.rhel10.2.x86_64.rpm pgdg 1.2 53.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/jsquery_15-1.2-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 jsquery_15 jsquery_15-1.2-10PGDG.rhel10.1.x86_64.rpm pgdg 1.2 53.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/jsquery_15-1.2-10PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 jsquery_15 jsquery_15-1.2-6PGDG.rhel10.2.x86_64.rpm pgdg 1.2 52.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/jsquery_15-1.2-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 jsquery_15 jsquery_15-1.2-4PGDG.rhel10.x86_64.rpm pgdg 1.2 52.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/jsquery_15-1.2-4PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 jsquery_15 jsquery_15-1.2-10PGDG.rhel10.3.aarch64.rpm pgdg 1.2 51.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/jsquery_15-1.2-10PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 jsquery_15 jsquery_15-1.2-10PGDG.rhel10.2.aarch64.rpm pgdg 1.2 51.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/jsquery_15-1.2-10PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 jsquery_15 jsquery_15-1.2-10PGDG.rhel10.1.aarch64.rpm pgdg 1.2 51.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/jsquery_15-1.2-10PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 jsquery_15 jsquery_15-1.2-6PGDG.rhel10.2.aarch64.rpm pgdg 1.2 50.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/jsquery_15-1.2-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 jsquery_15 jsquery_15-1.2-4PGDG.rhel10.aarch64.rpm pgdg 1.2 50.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/jsquery_15-1.2-4PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-4.pgdg12+1_amd64.deb pgdg 1.2 119.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-4.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg12+2_amd64.deb pgdg 1.2 124.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg12+1_amd64.deb pgdg 1.2 124.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-4.pgdg12+1_arm64.deb pgdg 1.2 116.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-4.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg12+2_arm64.deb pgdg 1.2 121.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg12+1_arm64.deb pgdg 1.2 120.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-4.pgdg13+1_amd64.deb pgdg 1.2 119.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-4.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg13+2_amd64.deb pgdg 1.2 124.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg13+1_amd64.deb pgdg 1.2 124.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-4.pgdg13+1_arm64.deb pgdg 1.2 116.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-4.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg13+2_arm64.deb pgdg 1.2 121.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg13+1_arm64.deb pgdg 1.2 121.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-4.pgdg22.04+1_amd64.deb pgdg 1.2 127.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-4.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg22.04+2_amd64.deb pgdg 1.2 132.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg22.04+1_amd64.deb pgdg 1.2 132.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-4.pgdg22.04+1_arm64.deb pgdg 1.2 124.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-4.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg22.04+2_arm64.deb pgdg 1.2 129.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg22.04+1_arm64.deb pgdg 1.2 129.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-4.pgdg24.04+1_amd64.deb pgdg 1.2 119.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-4.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg24.04+2_amd64.deb pgdg 1.2 124.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg24.04+1_amd64.deb pgdg 1.2 124.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-4.pgdg24.04+1_arm64.deb pgdg 1.2 116.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-4.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg24.04+2_arm64.deb pgdg 1.2 121.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg24.04+1_arm64.deb pgdg 1.2 121.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-4.pgdg26.04+1_amd64.deb pgdg 1.2 118.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-4.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg26.04+2_amd64.deb pgdg 1.2 123.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg26.04+1_amd64.deb pgdg 1.2 123.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-4.pgdg26.04+1_arm64.deb pgdg 1.2 114.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-4.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg26.04+2_arm64.deb pgdg 1.2 119.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg26.04+1_arm64.deb pgdg 1.2 119.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `jsquery` 扩展的 RPM 包：

```bash
pig build pkg jsquery         # 构建 RPM 包
```


## 安装

您可以直接安装 `jsquery` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 仓库已经添加并启用：

```bash
pig repo add pgdg -u          # 添加 PGDG 仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install jsquery
```

```bash {tab="pig" value="pig"}
pig ext install -y jsquery -v 19  # PG 19
pig ext install -y jsquery -v 18  # PG 18
pig ext install -y jsquery -v 17  # PG 17
pig ext install -y jsquery -v 16  # PG 16
pig ext install -y jsquery -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y jsquery_19       # PG 19
dnf install -y jsquery_18       # PG 18
dnf install -y jsquery_17       # PG 17
dnf install -y jsquery_16       # PG 16
dnf install -y jsquery_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-jsquery   # PG 19
apt install -y postgresql-18-jsquery   # PG 18
apt install -y postgresql-17-jsquery   # PG 17
apt install -y postgresql-16-jsquery   # PG 16
apt install -y postgresql-15-jsquery   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "jsquery";
```




## 用法

> [jsquery: 用于 jsonb 检索的数据类型](https://github.com/postgrespro/jsquery)

JsQuery 提供了一种 JSONB 数据查询语言，类似于 tsquery 之于全文搜索的作用。它提供了一种简洁的方式来搜索嵌套对象和数组，并支持通过 GIN 建立索引。

### 运算符

| 运算符 | 描述 |
|--------|------|
| `@@` | 匹配运算符：测试 jsonb 值是否匹配 jsquery 表达式 |

### 查询语法

表达式遵循 `路径 运算符 值` 的模式：

**二元运算符：**
- `=`（相等）、`>`、`>=`、`<`、`<=`（比较）
- `IN`（列表成员）
- `&&`（重叠）、`@>`（包含）、`<@`（被包含）

**一元运算符：**
- `= *`（存在性检查）
- `IS ARRAY`、`IS NUMERIC`、`IS OBJECT`、`IS STRING`、`IS BOOLEAN`（类型检查）

### 路径表达式

| 符号 | 含义 |
|------|------|
| `#` | 任意数组索引 |
| `#N` | 特定数组索引 N |
| `%` | 任意对象键 |
| `*` | 任意键/索引序列 |
| `@#` | 数组/对象长度 |
| `$` | 整个文档 |

"全部"语义（所有元素必须匹配）：
- `#:` -- 所有数组元素
- `%:` -- 所有对象键
- `*:` -- 所有嵌套路径

### 示例

简单值匹配：

```sql
SELECT * FROM jsonb_table WHERE data @@ 'name = "Alice"';
SELECT * FROM jsonb_table WHERE data @@ 'age > 21';
SELECT * FROM jsonb_table WHERE data @@ 'tags.#: IS STRING';
```

逻辑组合：

```sql
SELECT * FROM jsonb_table WHERE data @@ 'a = 1 AND (b = 2 OR c = 3)';
```

数组元素匹配（查找同时满足两个条件的数组元素）：

```sql
SELECT * FROM jsonb_table WHERE data @@ '#(a = 1 AND b = 2)';
```

对象键范围匹配：

```sql
SELECT * FROM jsonb_table WHERE data @@ '%($ >= 10 AND $ <= 20)';
```

### GIN 索引

两种运算符类适用于不同的查询模式：

```sql
-- 最适合已知完整路径时的范围和精确搜索
CREATE INDEX ON jsonb_table USING gin (data jsonb_path_value_ops);

-- 最适合精确值搜索；支持路径中使用 % 和 *
CREATE INDEX ON jsonb_table USING gin (data jsonb_value_path_ops);
```

索引使用的优化提示：

```sql
SELECT * FROM jsonb_table WHERE data @@ 'x = 1 /*-- index */ AND y = 2';
SELECT * FROM jsonb_table WHERE data @@ 'x = 1 /*-- noindex */ AND y = 2';
```

### 通过 CHECK 约束进行模式校验

```sql
CREATE TABLE documents (
    id serial PRIMARY KEY,
    data jsonb CHECK (data @@ 'name IS STRING AND similar_ids.#: IS NUMERIC'::jsquery)
);
```
