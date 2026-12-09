---
title: "sequential_uuids"
linkTitle: "sequential_uuids"
description: "生成连续生成的UUID"
weight: 4570
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/tvondra/sequential-uuids">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">tvondra/sequential-uuids</div>
    <div class="ext-card__desc">https://github.com/tvondra/sequential-uuids</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/sequential-uuids-1.0.3.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">sequential-uuids-1.0.3.tar.gz</div>
    <div class="ext-card__desc">sequential-uuids-1.0.3.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`sequential_uuids`**](/ext/e/sequential_uuids) | `1.0.3` | <a class="ext-badge ext-badge--cate func" href="/ext/cate/func">FUNC</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 4570  | [**`sequential_uuids`**](/ext/e/sequential_uuids) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`pg_uuidv7`](/ext/e/pg_uuidv7) [`snowflake`](/ext/e/snowflake) [`pg_idkit`](/ext/e/pg_idkit) [`pgx_ulid`](/ext/e/pgx_ulid) [`pg_uuid_v8`](/ext/e/pg_uuid_v8) [`uuid-ossp`](/ext/e/uuid-ossp) [`typeid`](/ext/e/typeid) [`permuteseq`](/ext/e/permuteseq) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#func) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.0.3` | {{< pgvers "19,18,17,16,15" >}} | `sequential_uuids` | - |
| [**RPM**](/ext/rpm#func) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.0.3` | {{< pgvers "19,18,17,16,15" >}} | `sequential_uuids_$v` | - |
| [**DEB**](/ext/deb#func) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.0.3` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-sequential-uuids` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PGDG 1.0.3 3 | AVAIL PGDG 1.0.3 2 | AVAIL PGDG 1.0.3 2 | AVAIL PGDG 1.0.3 2 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PGDG 1.0.3 3 | AVAIL PGDG 1.0.3 2 | AVAIL PGDG 1.0.3 2 | AVAIL PGDG 1.0.3 2 |
| el9.x86_64 | AVAIL PGDG 1.0.3 4 | AVAIL PGDG 1.0.3 6 | AVAIL PGDG 1.0.3 6 | AVAIL PGDG 1.0.3 6 | AVAIL PGDG 1.0.3 6 |
| el9.aarch64 | AVAIL PGDG 1.0.3 4 | AVAIL PGDG 1.0.3 6 | AVAIL PGDG 1.0.3 6 | AVAIL PGDG 1.0.3 6 | AVAIL PGDG 1.0.3 6 |
| el10.x86_64 | AVAIL PGDG 1.0.3 4 | AVAIL PGDG 1.0.3 6 | AVAIL PGDG 1.0.3 6 | AVAIL PGDG 1.0.3 6 | AVAIL PGDG 1.0.3 6 |
| el10.aarch64 | AVAIL PGDG 1.0.3 4 | AVAIL PGDG 1.0.3 6 | AVAIL PGDG 1.0.3 6 | AVAIL PGDG 1.0.3 6 | AVAIL PGDG 1.0.3 6 |
| d12.x86_64 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 |
| d12.aarch64 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 |
| d13.x86_64 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 |
| d13.aarch64 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 |
| u22.x86_64 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 |
| u22.aarch64 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 |
| u24.x86_64 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 |
| u24.aarch64 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 |
| u26.x86_64 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 |
| u26.aarch64 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 | AVAIL PIGSTY 1.0.3 1 |
@ el9.x86_64 19 sequential_uuids_19 sequential_uuids_19-1.0.3-8PGDG.rhel9.9.x86_64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/sequential_uuids_19-1.0.3-8PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 sequential_uuids_19 sequential_uuids_19-1.0.3-8PGDG.rhel9.8.x86_64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/sequential_uuids_19-1.0.3-8PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 sequential_uuids_19 sequential_uuids_19-1.0.3-8PGDG.rhel9.7.x86_64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/sequential_uuids_19-1.0.3-8PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 19 sequential_uuids_19 sequential_uuids_19-1.0.3-1PGSTY.el9.x86_64.rpm pigsty 1.0.3 19.2KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/sequential_uuids_19-1.0.3-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 sequential_uuids_19 sequential_uuids_19-1.0.3-8PGDG.rhel9.9.aarch64.rpm pgdg 1.0.3 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/sequential_uuids_19-1.0.3-8PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 sequential_uuids_19 sequential_uuids_19-1.0.3-8PGDG.rhel9.8.aarch64.rpm pgdg 1.0.3 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/sequential_uuids_19-1.0.3-8PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 sequential_uuids_19 sequential_uuids_19-1.0.3-8PGDG.rhel9.7.aarch64.rpm pgdg 1.0.3 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/sequential_uuids_19-1.0.3-8PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 19 sequential_uuids_19 sequential_uuids_19-1.0.3-1PGSTY.el9.aarch64.rpm pigsty 1.0.3 19.0KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/sequential_uuids_19-1.0.3-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 sequential_uuids_19 sequential_uuids_19-1.0.3-8PGDG.rhel10.3.x86_64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/sequential_uuids_19-1.0.3-8PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 sequential_uuids_19 sequential_uuids_19-1.0.3-8PGDG.rhel10.2.x86_64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/sequential_uuids_19-1.0.3-8PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 sequential_uuids_19 sequential_uuids_19-1.0.3-8PGDG.rhel10.1.x86_64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/sequential_uuids_19-1.0.3-8PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 19 sequential_uuids_19 sequential_uuids_19-1.0.3-1PGSTY.el10.x86_64.rpm pigsty 1.0.3 19.0KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/sequential_uuids_19-1.0.3-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 sequential_uuids_19 sequential_uuids_19-1.0.3-8PGDG.rhel10.3.aarch64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/sequential_uuids_19-1.0.3-8PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 sequential_uuids_19 sequential_uuids_19-1.0.3-8PGDG.rhel10.2.aarch64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/sequential_uuids_19-1.0.3-8PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 sequential_uuids_19 sequential_uuids_19-1.0.3-8PGDG.rhel10.1.aarch64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/sequential_uuids_19-1.0.3-8PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 19 sequential_uuids_19 sequential_uuids_19-1.0.3-1PGSTY.el10.aarch64.rpm pigsty 1.0.3 19.0KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/sequential_uuids_19-1.0.3-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-sequential-uuids postgresql-19-sequential-uuids_1.0.3-1PGSTY~bookworm_amd64.deb pigsty 1.0.3 12.9KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/s/sequential-uuids/postgresql-19-sequential-uuids_1.0.3-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-sequential-uuids postgresql-19-sequential-uuids_1.0.3-1PGSTY~bookworm_arm64.deb pigsty 1.0.3 12.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/s/sequential-uuids/postgresql-19-sequential-uuids_1.0.3-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-sequential-uuids postgresql-19-sequential-uuids_1.0.3-1PGSTY~trixie_amd64.deb pigsty 1.0.3 12.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/s/sequential-uuids/postgresql-19-sequential-uuids_1.0.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-sequential-uuids postgresql-19-sequential-uuids_1.0.3-1PGSTY~trixie_arm64.deb pigsty 1.0.3 12.9KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/s/sequential-uuids/postgresql-19-sequential-uuids_1.0.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-sequential-uuids postgresql-19-sequential-uuids_1.0.3-1PGSTY~jammy_amd64.deb pigsty 1.0.3 13.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/s/sequential-uuids/postgresql-19-sequential-uuids_1.0.3-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-sequential-uuids postgresql-19-sequential-uuids_1.0.3-1PGSTY~jammy_arm64.deb pigsty 1.0.3 13.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/s/sequential-uuids/postgresql-19-sequential-uuids_1.0.3-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-sequential-uuids postgresql-19-sequential-uuids_1.0.3-1PGSTY~noble_amd64.deb pigsty 1.0.3 13.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/s/sequential-uuids/postgresql-19-sequential-uuids_1.0.3-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-sequential-uuids postgresql-19-sequential-uuids_1.0.3-1PGSTY~noble_arm64.deb pigsty 1.0.3 13.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/s/sequential-uuids/postgresql-19-sequential-uuids_1.0.3-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-sequential-uuids postgresql-19-sequential-uuids_1.0.3-1PGSTY~resolute_amd64.deb pigsty 1.0.3 13.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/s/sequential-uuids/postgresql-19-sequential-uuids_1.0.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-sequential-uuids postgresql-19-sequential-uuids_1.0.3-1PGSTY~resolute_arm64.deb pigsty 1.0.3 13.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/s/sequential-uuids/postgresql-19-sequential-uuids_1.0.3-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 sequential_uuids_18 sequential_uuids_18-1.0.3-8PGDG.rhel8.10.x86_64.rpm pgdg 1.0.3 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/sequential_uuids_18-1.0.3-8PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 sequential_uuids_18 sequential_uuids_18-1.0.3-2PGDG.rhel8.x86_64.rpm pgdg 1.0.3 16.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/sequential_uuids_18-1.0.3-2PGDG.rhel8.x86_64.rpm
@ el8.x86_64 18 sequential_uuids_18 sequential_uuids_18-1.0.3-1PGSTY.el8.x86_64.rpm pigsty 1.0.3 18.8KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/sequential_uuids_18-1.0.3-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 sequential_uuids_18 sequential_uuids_18-1.0.3-8PGDG.rhel8.10.aarch64.rpm pgdg 1.0.3 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/sequential_uuids_18-1.0.3-8PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 sequential_uuids_18 sequential_uuids_18-1.0.3-2PGDG.rhel8.aarch64.rpm pgdg 1.0.3 16.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/sequential_uuids_18-1.0.3-2PGDG.rhel8.aarch64.rpm
@ el8.aarch64 18 sequential_uuids_18 sequential_uuids_18-1.0.3-1PGSTY.el8.aarch64.rpm pigsty 1.0.3 19.0KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/sequential_uuids_18-1.0.3-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 sequential_uuids_18 sequential_uuids_18-1.0.3-8PGDG.rhel9.9.x86_64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/sequential_uuids_18-1.0.3-8PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 sequential_uuids_18 sequential_uuids_18-1.0.3-8PGDG.rhel9.8.x86_64.rpm pgdg 1.0.3 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/sequential_uuids_18-1.0.3-8PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 sequential_uuids_18 sequential_uuids_18-1.0.3-8PGDG.rhel9.7.x86_64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/sequential_uuids_18-1.0.3-8PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 sequential_uuids_18 sequential_uuids_18-1.0.3-4PGDG.rhel9.8.x86_64.rpm pgdg 1.0.3 15.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/sequential_uuids_18-1.0.3-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 sequential_uuids_18 sequential_uuids_18-1.0.3-2PGDG.rhel9.x86_64.rpm pgdg 1.0.3 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/sequential_uuids_18-1.0.3-2PGDG.rhel9.x86_64.rpm
@ el9.x86_64 18 sequential_uuids_18 sequential_uuids_18-1.0.3-1PGSTY.el9.x86_64.rpm pigsty 1.0.3 19.2KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/sequential_uuids_18-1.0.3-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 sequential_uuids_18 sequential_uuids_18-1.0.3-8PGDG.rhel9.9.aarch64.rpm pgdg 1.0.3 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/sequential_uuids_18-1.0.3-8PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 sequential_uuids_18 sequential_uuids_18-1.0.3-8PGDG.rhel9.8.aarch64.rpm pgdg 1.0.3 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/sequential_uuids_18-1.0.3-8PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 sequential_uuids_18 sequential_uuids_18-1.0.3-8PGDG.rhel9.7.aarch64.rpm pgdg 1.0.3 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/sequential_uuids_18-1.0.3-8PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 sequential_uuids_18 sequential_uuids_18-1.0.3-4PGDG.rhel9.8.aarch64.rpm pgdg 1.0.3 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/sequential_uuids_18-1.0.3-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 sequential_uuids_18 sequential_uuids_18-1.0.3-2PGDG.rhel9.aarch64.rpm pgdg 1.0.3 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/sequential_uuids_18-1.0.3-2PGDG.rhel9.aarch64.rpm
@ el9.aarch64 18 sequential_uuids_18 sequential_uuids_18-1.0.3-1PGSTY.el9.aarch64.rpm pigsty 1.0.3 19.0KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/sequential_uuids_18-1.0.3-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 sequential_uuids_18 sequential_uuids_18-1.0.3-8PGDG.rhel10.3.x86_64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/sequential_uuids_18-1.0.3-8PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 sequential_uuids_18 sequential_uuids_18-1.0.3-8PGDG.rhel10.2.x86_64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/sequential_uuids_18-1.0.3-8PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 sequential_uuids_18 sequential_uuids_18-1.0.3-8PGDG.rhel10.1.x86_64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/sequential_uuids_18-1.0.3-8PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 sequential_uuids_18 sequential_uuids_18-1.0.3-4PGDG.rhel10.2.x86_64.rpm pgdg 1.0.3 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/sequential_uuids_18-1.0.3-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 sequential_uuids_18 sequential_uuids_18-1.0.3-2PGDG.rhel10.x86_64.rpm pgdg 1.0.3 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/sequential_uuids_18-1.0.3-2PGDG.rhel10.x86_64.rpm
@ el10.x86_64 18 sequential_uuids_18 sequential_uuids_18-1.0.3-1PGSTY.el10.x86_64.rpm pigsty 1.0.3 19.0KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/sequential_uuids_18-1.0.3-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 sequential_uuids_18 sequential_uuids_18-1.0.3-8PGDG.rhel10.3.aarch64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/sequential_uuids_18-1.0.3-8PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 sequential_uuids_18 sequential_uuids_18-1.0.3-8PGDG.rhel10.2.aarch64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/sequential_uuids_18-1.0.3-8PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 sequential_uuids_18 sequential_uuids_18-1.0.3-8PGDG.rhel10.1.aarch64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/sequential_uuids_18-1.0.3-8PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 sequential_uuids_18 sequential_uuids_18-1.0.3-4PGDG.rhel10.2.aarch64.rpm pgdg 1.0.3 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/sequential_uuids_18-1.0.3-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 sequential_uuids_18 sequential_uuids_18-1.0.3-2PGDG.rhel10.aarch64.rpm pgdg 1.0.3 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/sequential_uuids_18-1.0.3-2PGDG.rhel10.aarch64.rpm
@ el10.aarch64 18 sequential_uuids_18 sequential_uuids_18-1.0.3-1PGSTY.el10.aarch64.rpm pigsty 1.0.3 19.0KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/sequential_uuids_18-1.0.3-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-sequential-uuids postgresql-18-sequential-uuids_1.0.3-1PGSTY~bookworm_amd64.deb pigsty 1.0.3 12.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/s/sequential-uuids/postgresql-18-sequential-uuids_1.0.3-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-sequential-uuids postgresql-18-sequential-uuids_1.0.3-1PGSTY~bookworm_arm64.deb pigsty 1.0.3 12.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/s/sequential-uuids/postgresql-18-sequential-uuids_1.0.3-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-sequential-uuids postgresql-18-sequential-uuids_1.0.3-1PGSTY~trixie_amd64.deb pigsty 1.0.3 12.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/s/sequential-uuids/postgresql-18-sequential-uuids_1.0.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-sequential-uuids postgresql-18-sequential-uuids_1.0.3-1PGSTY~trixie_arm64.deb pigsty 1.0.3 12.9KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/s/sequential-uuids/postgresql-18-sequential-uuids_1.0.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-sequential-uuids postgresql-18-sequential-uuids_1.0.3-1PGSTY~jammy_amd64.deb pigsty 1.0.3 13.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/s/sequential-uuids/postgresql-18-sequential-uuids_1.0.3-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-sequential-uuids postgresql-18-sequential-uuids_1.0.3-1PGSTY~jammy_arm64.deb pigsty 1.0.3 13.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/s/sequential-uuids/postgresql-18-sequential-uuids_1.0.3-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-sequential-uuids postgresql-18-sequential-uuids_1.0.3-1PGSTY~noble_amd64.deb pigsty 1.0.3 13.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/s/sequential-uuids/postgresql-18-sequential-uuids_1.0.3-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-sequential-uuids postgresql-18-sequential-uuids_1.0.3-1PGSTY~noble_arm64.deb pigsty 1.0.3 13.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/s/sequential-uuids/postgresql-18-sequential-uuids_1.0.3-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-sequential-uuids postgresql-18-sequential-uuids_1.0.3-1PGSTY~resolute_amd64.deb pigsty 1.0.3 13.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/s/sequential-uuids/postgresql-18-sequential-uuids_1.0.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-sequential-uuids postgresql-18-sequential-uuids_1.0.3-1PGSTY~resolute_arm64.deb pigsty 1.0.3 13.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/s/sequential-uuids/postgresql-18-sequential-uuids_1.0.3-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 sequential_uuids_17 sequential_uuids_17-1.0.3-8PGDG.rhel8.10.x86_64.rpm pgdg 1.0.3 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/sequential_uuids_17-1.0.3-8PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 sequential_uuids_17 sequential_uuids_17-1.0.3-1PGSTY.el8.x86_64.rpm pigsty 1.0.3 18.8KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/sequential_uuids_17-1.0.3-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 sequential_uuids_17 sequential_uuids_17-1.0.3-8PGDG.rhel8.10.aarch64.rpm pgdg 1.0.3 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/sequential_uuids_17-1.0.3-8PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 sequential_uuids_17 sequential_uuids_17-1.0.3-1PGSTY.el8.aarch64.rpm pigsty 1.0.3 19.0KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/sequential_uuids_17-1.0.3-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 sequential_uuids_17 sequential_uuids_17-1.0.3-8PGDG.rhel9.9.x86_64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/sequential_uuids_17-1.0.3-8PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 sequential_uuids_17 sequential_uuids_17-1.0.3-8PGDG.rhel9.8.x86_64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/sequential_uuids_17-1.0.3-8PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 sequential_uuids_17 sequential_uuids_17-1.0.3-8PGDG.rhel9.7.x86_64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/sequential_uuids_17-1.0.3-8PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 sequential_uuids_17 sequential_uuids_17-1.0.3-4PGDG.rhel9.8.x86_64.rpm pgdg 1.0.3 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/sequential_uuids_17-1.0.3-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 sequential_uuids_17 sequential_uuids_17-1.0.3-1PGSTY.el9.x86_64.rpm pigsty 1.0.3 19.2KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/sequential_uuids_17-1.0.3-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 17 sequential_uuids_17 sequential_uuids_17-1.0.2-5PGDG.rhel9.x86_64.rpm pgdg 1.0.2 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/sequential_uuids_17-1.0.2-5PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 sequential_uuids_17 sequential_uuids_17-1.0.3-8PGDG.rhel9.9.aarch64.rpm pgdg 1.0.3 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/sequential_uuids_17-1.0.3-8PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 sequential_uuids_17 sequential_uuids_17-1.0.3-8PGDG.rhel9.8.aarch64.rpm pgdg 1.0.3 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/sequential_uuids_17-1.0.3-8PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 sequential_uuids_17 sequential_uuids_17-1.0.3-8PGDG.rhel9.7.aarch64.rpm pgdg 1.0.3 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/sequential_uuids_17-1.0.3-8PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 sequential_uuids_17 sequential_uuids_17-1.0.3-4PGDG.rhel9.8.aarch64.rpm pgdg 1.0.3 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/sequential_uuids_17-1.0.3-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 sequential_uuids_17 sequential_uuids_17-1.0.3-1PGSTY.el9.aarch64.rpm pigsty 1.0.3 19.0KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/sequential_uuids_17-1.0.3-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 17 sequential_uuids_17 sequential_uuids_17-1.0.2-5PGDG.rhel9.aarch64.rpm pgdg 1.0.2 15.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/sequential_uuids_17-1.0.2-5PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 sequential_uuids_17 sequential_uuids_17-1.0.3-8PGDG.rhel10.3.x86_64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/sequential_uuids_17-1.0.3-8PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 sequential_uuids_17 sequential_uuids_17-1.0.3-8PGDG.rhel10.2.x86_64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/sequential_uuids_17-1.0.3-8PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 sequential_uuids_17 sequential_uuids_17-1.0.3-8PGDG.rhel10.1.x86_64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/sequential_uuids_17-1.0.3-8PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 sequential_uuids_17 sequential_uuids_17-1.0.3-4PGDG.rhel10.2.x86_64.rpm pgdg 1.0.3 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/sequential_uuids_17-1.0.3-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 sequential_uuids_17 sequential_uuids_17-1.0.3-2PGDG.rhel10.x86_64.rpm pgdg 1.0.3 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/sequential_uuids_17-1.0.3-2PGDG.rhel10.x86_64.rpm
@ el10.x86_64 17 sequential_uuids_17 sequential_uuids_17-1.0.3-1PGSTY.el10.x86_64.rpm pigsty 1.0.3 18.9KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/sequential_uuids_17-1.0.3-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 sequential_uuids_17 sequential_uuids_17-1.0.3-8PGDG.rhel10.3.aarch64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/sequential_uuids_17-1.0.3-8PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 sequential_uuids_17 sequential_uuids_17-1.0.3-8PGDG.rhel10.2.aarch64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/sequential_uuids_17-1.0.3-8PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 sequential_uuids_17 sequential_uuids_17-1.0.3-8PGDG.rhel10.1.aarch64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/sequential_uuids_17-1.0.3-8PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 sequential_uuids_17 sequential_uuids_17-1.0.3-4PGDG.rhel10.2.aarch64.rpm pgdg 1.0.3 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/sequential_uuids_17-1.0.3-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 sequential_uuids_17 sequential_uuids_17-1.0.3-2PGDG.rhel10.aarch64.rpm pgdg 1.0.3 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/sequential_uuids_17-1.0.3-2PGDG.rhel10.aarch64.rpm
@ el10.aarch64 17 sequential_uuids_17 sequential_uuids_17-1.0.3-1PGSTY.el10.aarch64.rpm pigsty 1.0.3 19.0KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/sequential_uuids_17-1.0.3-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-sequential-uuids postgresql-17-sequential-uuids_1.0.3-1PGSTY~bookworm_amd64.deb pigsty 1.0.3 12.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/s/sequential-uuids/postgresql-17-sequential-uuids_1.0.3-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-sequential-uuids postgresql-17-sequential-uuids_1.0.3-1PGSTY~bookworm_arm64.deb pigsty 1.0.3 12.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/s/sequential-uuids/postgresql-17-sequential-uuids_1.0.3-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-sequential-uuids postgresql-17-sequential-uuids_1.0.3-1PGSTY~trixie_amd64.deb pigsty 1.0.3 12.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/s/sequential-uuids/postgresql-17-sequential-uuids_1.0.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-sequential-uuids postgresql-17-sequential-uuids_1.0.3-1PGSTY~trixie_arm64.deb pigsty 1.0.3 12.9KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/s/sequential-uuids/postgresql-17-sequential-uuids_1.0.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-sequential-uuids postgresql-17-sequential-uuids_1.0.3-1PGSTY~jammy_amd64.deb pigsty 1.0.3 13.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/s/sequential-uuids/postgresql-17-sequential-uuids_1.0.3-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-sequential-uuids postgresql-17-sequential-uuids_1.0.3-1PGSTY~jammy_arm64.deb pigsty 1.0.3 13.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/s/sequential-uuids/postgresql-17-sequential-uuids_1.0.3-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-sequential-uuids postgresql-17-sequential-uuids_1.0.3-1PGSTY~noble_amd64.deb pigsty 1.0.3 13.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/s/sequential-uuids/postgresql-17-sequential-uuids_1.0.3-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-sequential-uuids postgresql-17-sequential-uuids_1.0.3-1PGSTY~noble_arm64.deb pigsty 1.0.3 13.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/s/sequential-uuids/postgresql-17-sequential-uuids_1.0.3-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-sequential-uuids postgresql-17-sequential-uuids_1.0.3-1PGSTY~resolute_amd64.deb pigsty 1.0.3 13.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/s/sequential-uuids/postgresql-17-sequential-uuids_1.0.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-sequential-uuids postgresql-17-sequential-uuids_1.0.3-1PGSTY~resolute_arm64.deb pigsty 1.0.3 13.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/s/sequential-uuids/postgresql-17-sequential-uuids_1.0.3-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 sequential_uuids_16 sequential_uuids_16-1.0.3-8PGDG.rhel8.10.x86_64.rpm pgdg 1.0.3 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/sequential_uuids_16-1.0.3-8PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 sequential_uuids_16 sequential_uuids_16-1.0.3-1PGSTY.el8.x86_64.rpm pigsty 1.0.3 18.8KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/sequential_uuids_16-1.0.3-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 sequential_uuids_16 sequential_uuids_16-1.0.3-8PGDG.rhel8.10.aarch64.rpm pgdg 1.0.3 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/sequential_uuids_16-1.0.3-8PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 sequential_uuids_16 sequential_uuids_16-1.0.3-1PGSTY.el8.aarch64.rpm pigsty 1.0.3 19.0KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/sequential_uuids_16-1.0.3-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 sequential_uuids_16 sequential_uuids_16-1.0.3-8PGDG.rhel9.9.x86_64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/sequential_uuids_16-1.0.3-8PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 sequential_uuids_16 sequential_uuids_16-1.0.3-8PGDG.rhel9.8.x86_64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/sequential_uuids_16-1.0.3-8PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 sequential_uuids_16 sequential_uuids_16-1.0.3-8PGDG.rhel9.7.x86_64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/sequential_uuids_16-1.0.3-8PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 sequential_uuids_16 sequential_uuids_16-1.0.3-4PGDG.rhel9.8.x86_64.rpm pgdg 1.0.3 15.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/sequential_uuids_16-1.0.3-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 sequential_uuids_16 sequential_uuids_16-1.0.3-1PGSTY.el9.x86_64.rpm pigsty 1.0.3 19.2KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/sequential_uuids_16-1.0.3-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 16 sequential_uuids_16 sequential_uuids_16-1.0.2-4PGDG.rhel9.x86_64.rpm pgdg 1.0.2 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/sequential_uuids_16-1.0.2-4PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 sequential_uuids_16 sequential_uuids_16-1.0.3-8PGDG.rhel9.9.aarch64.rpm pgdg 1.0.3 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/sequential_uuids_16-1.0.3-8PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 sequential_uuids_16 sequential_uuids_16-1.0.3-8PGDG.rhel9.8.aarch64.rpm pgdg 1.0.3 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/sequential_uuids_16-1.0.3-8PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 sequential_uuids_16 sequential_uuids_16-1.0.3-8PGDG.rhel9.7.aarch64.rpm pgdg 1.0.3 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/sequential_uuids_16-1.0.3-8PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 sequential_uuids_16 sequential_uuids_16-1.0.3-4PGDG.rhel9.8.aarch64.rpm pgdg 1.0.3 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/sequential_uuids_16-1.0.3-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 sequential_uuids_16 sequential_uuids_16-1.0.3-1PGSTY.el9.aarch64.rpm pigsty 1.0.3 18.9KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/sequential_uuids_16-1.0.3-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 16 sequential_uuids_16 sequential_uuids_16-1.0.2-4PGDG.rhel9.aarch64.rpm pgdg 1.0.2 15.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/sequential_uuids_16-1.0.2-4PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 sequential_uuids_16 sequential_uuids_16-1.0.3-8PGDG.rhel10.3.x86_64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/sequential_uuids_16-1.0.3-8PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 sequential_uuids_16 sequential_uuids_16-1.0.3-8PGDG.rhel10.2.x86_64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/sequential_uuids_16-1.0.3-8PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 sequential_uuids_16 sequential_uuids_16-1.0.3-8PGDG.rhel10.1.x86_64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/sequential_uuids_16-1.0.3-8PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 sequential_uuids_16 sequential_uuids_16-1.0.3-4PGDG.rhel10.2.x86_64.rpm pgdg 1.0.3 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/sequential_uuids_16-1.0.3-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 sequential_uuids_16 sequential_uuids_16-1.0.3-2PGDG.rhel10.x86_64.rpm pgdg 1.0.3 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/sequential_uuids_16-1.0.3-2PGDG.rhel10.x86_64.rpm
@ el10.x86_64 16 sequential_uuids_16 sequential_uuids_16-1.0.3-1PGSTY.el10.x86_64.rpm pigsty 1.0.3 18.9KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/sequential_uuids_16-1.0.3-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 sequential_uuids_16 sequential_uuids_16-1.0.3-8PGDG.rhel10.3.aarch64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/sequential_uuids_16-1.0.3-8PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 sequential_uuids_16 sequential_uuids_16-1.0.3-8PGDG.rhel10.2.aarch64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/sequential_uuids_16-1.0.3-8PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 sequential_uuids_16 sequential_uuids_16-1.0.3-8PGDG.rhel10.1.aarch64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/sequential_uuids_16-1.0.3-8PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 sequential_uuids_16 sequential_uuids_16-1.0.3-4PGDG.rhel10.2.aarch64.rpm pgdg 1.0.3 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/sequential_uuids_16-1.0.3-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 sequential_uuids_16 sequential_uuids_16-1.0.3-2PGDG.rhel10.aarch64.rpm pgdg 1.0.3 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/sequential_uuids_16-1.0.3-2PGDG.rhel10.aarch64.rpm
@ el10.aarch64 16 sequential_uuids_16 sequential_uuids_16-1.0.3-1PGSTY.el10.aarch64.rpm pigsty 1.0.3 19.0KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/sequential_uuids_16-1.0.3-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-sequential-uuids postgresql-16-sequential-uuids_1.0.3-1PGSTY~bookworm_amd64.deb pigsty 1.0.3 12.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/s/sequential-uuids/postgresql-16-sequential-uuids_1.0.3-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-sequential-uuids postgresql-16-sequential-uuids_1.0.3-1PGSTY~bookworm_arm64.deb pigsty 1.0.3 12.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/s/sequential-uuids/postgresql-16-sequential-uuids_1.0.3-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-sequential-uuids postgresql-16-sequential-uuids_1.0.3-1PGSTY~trixie_amd64.deb pigsty 1.0.3 12.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/s/sequential-uuids/postgresql-16-sequential-uuids_1.0.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-sequential-uuids postgresql-16-sequential-uuids_1.0.3-1PGSTY~trixie_arm64.deb pigsty 1.0.3 12.9KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/s/sequential-uuids/postgresql-16-sequential-uuids_1.0.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-sequential-uuids postgresql-16-sequential-uuids_1.0.3-1PGSTY~jammy_amd64.deb pigsty 1.0.3 13.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/s/sequential-uuids/postgresql-16-sequential-uuids_1.0.3-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-sequential-uuids postgresql-16-sequential-uuids_1.0.3-1PGSTY~jammy_arm64.deb pigsty 1.0.3 13.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/s/sequential-uuids/postgresql-16-sequential-uuids_1.0.3-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-sequential-uuids postgresql-16-sequential-uuids_1.0.3-1PGSTY~noble_amd64.deb pigsty 1.0.3 13.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/s/sequential-uuids/postgresql-16-sequential-uuids_1.0.3-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-sequential-uuids postgresql-16-sequential-uuids_1.0.3-1PGSTY~noble_arm64.deb pigsty 1.0.3 13.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/s/sequential-uuids/postgresql-16-sequential-uuids_1.0.3-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-sequential-uuids postgresql-16-sequential-uuids_1.0.3-1PGSTY~resolute_amd64.deb pigsty 1.0.3 13.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/s/sequential-uuids/postgresql-16-sequential-uuids_1.0.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-sequential-uuids postgresql-16-sequential-uuids_1.0.3-1PGSTY~resolute_arm64.deb pigsty 1.0.3 13.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/s/sequential-uuids/postgresql-16-sequential-uuids_1.0.3-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 sequential_uuids_15 sequential_uuids_15-1.0.3-8PGDG.rhel8.10.x86_64.rpm pgdg 1.0.3 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/sequential_uuids_15-1.0.3-8PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 sequential_uuids_15 sequential_uuids_15-1.0.3-1PGSTY.el8.x86_64.rpm pigsty 1.0.3 18.8KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/sequential_uuids_15-1.0.3-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 sequential_uuids_15 sequential_uuids_15-1.0.3-8PGDG.rhel8.10.aarch64.rpm pgdg 1.0.3 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/sequential_uuids_15-1.0.3-8PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 sequential_uuids_15 sequential_uuids_15-1.0.3-1PGSTY.el8.aarch64.rpm pigsty 1.0.3 19.0KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/sequential_uuids_15-1.0.3-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 sequential_uuids_15 sequential_uuids_15-1.0.3-8PGDG.rhel9.9.x86_64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/sequential_uuids_15-1.0.3-8PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 sequential_uuids_15 sequential_uuids_15-1.0.3-8PGDG.rhel9.8.x86_64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/sequential_uuids_15-1.0.3-8PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 sequential_uuids_15 sequential_uuids_15-1.0.3-8PGDG.rhel9.7.x86_64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/sequential_uuids_15-1.0.3-8PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 sequential_uuids_15 sequential_uuids_15-1.0.3-4PGDG.rhel9.8.x86_64.rpm pgdg 1.0.3 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/sequential_uuids_15-1.0.3-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 sequential_uuids_15 sequential_uuids_15-1.0.3-1PGSTY.el9.x86_64.rpm pigsty 1.0.3 19.2KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/sequential_uuids_15-1.0.3-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 15 sequential_uuids_15 sequential_uuids_15-1.0.2-2.rhel9.x86_64.rpm pgdg 1.0.2 15.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/sequential_uuids_15-1.0.2-2.rhel9.x86_64.rpm
@ el9.aarch64 15 sequential_uuids_15 sequential_uuids_15-1.0.3-8PGDG.rhel9.9.aarch64.rpm pgdg 1.0.3 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/sequential_uuids_15-1.0.3-8PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 sequential_uuids_15 sequential_uuids_15-1.0.3-8PGDG.rhel9.8.aarch64.rpm pgdg 1.0.3 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/sequential_uuids_15-1.0.3-8PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 sequential_uuids_15 sequential_uuids_15-1.0.3-8PGDG.rhel9.7.aarch64.rpm pgdg 1.0.3 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/sequential_uuids_15-1.0.3-8PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 sequential_uuids_15 sequential_uuids_15-1.0.3-4PGDG.rhel9.8.aarch64.rpm pgdg 1.0.3 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/sequential_uuids_15-1.0.3-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 sequential_uuids_15 sequential_uuids_15-1.0.3-1PGSTY.el9.aarch64.rpm pigsty 1.0.3 19.0KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/sequential_uuids_15-1.0.3-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 15 sequential_uuids_15 sequential_uuids_15-1.0.2-2.rhel9.aarch64.rpm pgdg 1.0.2 15.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/sequential_uuids_15-1.0.2-2.rhel9.aarch64.rpm
@ el10.x86_64 15 sequential_uuids_15 sequential_uuids_15-1.0.3-8PGDG.rhel10.3.x86_64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/sequential_uuids_15-1.0.3-8PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 sequential_uuids_15 sequential_uuids_15-1.0.3-8PGDG.rhel10.2.x86_64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/sequential_uuids_15-1.0.3-8PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 sequential_uuids_15 sequential_uuids_15-1.0.3-8PGDG.rhel10.1.x86_64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/sequential_uuids_15-1.0.3-8PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 sequential_uuids_15 sequential_uuids_15-1.0.3-4PGDG.rhel10.2.x86_64.rpm pgdg 1.0.3 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/sequential_uuids_15-1.0.3-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 sequential_uuids_15 sequential_uuids_15-1.0.3-2PGDG.rhel10.x86_64.rpm pgdg 1.0.3 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/sequential_uuids_15-1.0.3-2PGDG.rhel10.x86_64.rpm
@ el10.x86_64 15 sequential_uuids_15 sequential_uuids_15-1.0.3-1PGSTY.el10.x86_64.rpm pigsty 1.0.3 18.9KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/sequential_uuids_15-1.0.3-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 sequential_uuids_15 sequential_uuids_15-1.0.3-8PGDG.rhel10.3.aarch64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/sequential_uuids_15-1.0.3-8PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 sequential_uuids_15 sequential_uuids_15-1.0.3-8PGDG.rhel10.2.aarch64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/sequential_uuids_15-1.0.3-8PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 sequential_uuids_15 sequential_uuids_15-1.0.3-8PGDG.rhel10.1.aarch64.rpm pgdg 1.0.3 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/sequential_uuids_15-1.0.3-8PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 sequential_uuids_15 sequential_uuids_15-1.0.3-4PGDG.rhel10.2.aarch64.rpm pgdg 1.0.3 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/sequential_uuids_15-1.0.3-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 sequential_uuids_15 sequential_uuids_15-1.0.3-2PGDG.rhel10.aarch64.rpm pgdg 1.0.3 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/sequential_uuids_15-1.0.3-2PGDG.rhel10.aarch64.rpm
@ el10.aarch64 15 sequential_uuids_15 sequential_uuids_15-1.0.3-1PGSTY.el10.aarch64.rpm pigsty 1.0.3 19.0KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/sequential_uuids_15-1.0.3-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-sequential-uuids postgresql-15-sequential-uuids_1.0.3-1PGSTY~bookworm_amd64.deb pigsty 1.0.3 12.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/s/sequential-uuids/postgresql-15-sequential-uuids_1.0.3-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-sequential-uuids postgresql-15-sequential-uuids_1.0.3-1PGSTY~bookworm_arm64.deb pigsty 1.0.3 12.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/s/sequential-uuids/postgresql-15-sequential-uuids_1.0.3-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-sequential-uuids postgresql-15-sequential-uuids_1.0.3-1PGSTY~trixie_amd64.deb pigsty 1.0.3 12.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/s/sequential-uuids/postgresql-15-sequential-uuids_1.0.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-sequential-uuids postgresql-15-sequential-uuids_1.0.3-1PGSTY~trixie_arm64.deb pigsty 1.0.3 12.9KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/s/sequential-uuids/postgresql-15-sequential-uuids_1.0.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-sequential-uuids postgresql-15-sequential-uuids_1.0.3-1PGSTY~jammy_amd64.deb pigsty 1.0.3 13.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/s/sequential-uuids/postgresql-15-sequential-uuids_1.0.3-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-sequential-uuids postgresql-15-sequential-uuids_1.0.3-1PGSTY~jammy_arm64.deb pigsty 1.0.3 13.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/s/sequential-uuids/postgresql-15-sequential-uuids_1.0.3-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-sequential-uuids postgresql-15-sequential-uuids_1.0.3-1PGSTY~noble_amd64.deb pigsty 1.0.3 13.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/s/sequential-uuids/postgresql-15-sequential-uuids_1.0.3-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-sequential-uuids postgresql-15-sequential-uuids_1.0.3-1PGSTY~noble_arm64.deb pigsty 1.0.3 13.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/s/sequential-uuids/postgresql-15-sequential-uuids_1.0.3-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-sequential-uuids postgresql-15-sequential-uuids_1.0.3-1PGSTY~resolute_amd64.deb pigsty 1.0.3 13.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/s/sequential-uuids/postgresql-15-sequential-uuids_1.0.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-sequential-uuids postgresql-15-sequential-uuids_1.0.3-1PGSTY~resolute_arm64.deb pigsty 1.0.3 13.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/s/sequential-uuids/postgresql-15-sequential-uuids_1.0.3-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `sequential_uuids` 扩展的 RPM / DEB 包：

```bash
pig build pkg sequential_uuids         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `sequential_uuids` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install sequential_uuids
```

```bash {tab="pig" value="pig"}
pig ext install -y sequential_uuids -v 19  # PG 19
pig ext install -y sequential_uuids -v 18  # PG 18
pig ext install -y sequential_uuids -v 17  # PG 17
pig ext install -y sequential_uuids -v 16  # PG 16
pig ext install -y sequential_uuids -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y sequential_uuids_19       # PG 19
dnf install -y sequential_uuids_18       # PG 18
dnf install -y sequential_uuids_17       # PG 17
dnf install -y sequential_uuids_16       # PG 16
dnf install -y sequential_uuids_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-sequential-uuids   # PG 19
apt install -y postgresql-18-sequential-uuids   # PG 18
apt install -y postgresql-17-sequential-uuids   # PG 17
apt install -y postgresql-16-sequential-uuids   # PG 16
apt install -y postgresql-15-sequential-uuids   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "sequential_uuids";
```




## 用法

> [sequential_uuids: 顺序 UUID 生成器，提供更好的索引局部性](https://github.com/tvondra/sequential-uuids)

生成具有顺序模式的 UUID，减少索引中的随机 I/O，同时保持足够的随机性以避免冲突。

```sql
CREATE EXTENSION sequential_uuids;
```

### 函数

| 函数 | 描述 |
|---|---|
| `uuid_sequence_nextval(sequence regclass, block_size int DEFAULT 65536, block_count int DEFAULT 65536)` | 基于序列生成顺序 UUID |
| `uuid_time_nextval(interval_length int DEFAULT 60, interval_count int DEFAULT 65536)` | 基于当前时间戳生成顺序 UUID |

### 示例

```sql
CREATE SEQUENCE my_seq;

-- 基于序列的 UUID 生成
SELECT uuid_sequence_nextval('my_seq'::regclass);

-- 基于时间的 UUID 生成（默认参数下约每 45 天循环一次）
SELECT uuid_time_nextval();

-- 用作列的默认值
CREATE TABLE orders (
  id uuid DEFAULT uuid_time_nextval() PRIMARY KEY,
  data text
);

-- 自定义块大小和数量
SELECT uuid_sequence_nextval('my_seq', 256, 65536);
SELECT uuid_time_nextval(120, 32768);
```
