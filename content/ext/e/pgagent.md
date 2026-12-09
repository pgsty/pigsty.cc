---
title: "pgagent"
linkTitle: "pgagent"
description: "PostgreSQL任务调度工具，与PGADMIN配合使用"
weight: 5880
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://www.pgadmin.org/docs/pgadmin4/development/pgagent.html">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">https://www.pgadmin.org/docs/pgadmin4/development/pgagent.html</div>
    <div class="ext-card__desc">https://www.pgadmin.org/docs/pgadmin4/development/pgagent.html</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgagent`**](/ext/e/pgagent) | `4.2.3` | <a class="ext-badge ext-badge--cate admin" href="/ext/cate/admin">ADMIN</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 5880  | [**`pgagent`**](/ext/e/pgagent) | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `pgagent` |
{.ext-table .wide .expand}

| **相关扩展** | [`pg_cron`](/ext/e/pg_cron) [`pg_task`](/ext/e/pg_task) [`pg_dbms_job`](/ext/e/pg_dbms_job) [`pg_dispatch`](/ext/e/pg_dispatch) [`pg_later`](/ext/e/pg_later) [`pg_jobmon`](/ext/e/pg_jobmon) [`pg_background`](/ext/e/pg_background) [`pg_durable`](/ext/e/pg_durable) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Deprecated upstream; the archived project will receive no further updates.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#admin) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `4.2.3` | {{< pgvers "19,18,17,16,15" >}} | `pgagent` | - |
| [**RPM**](/ext/rpm#admin) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `4.2.3` | {{< pgvers "19,18,17,16,15" >}} | `pgagent_$v` | - |
| [**DEB**](/ext/deb#admin) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `4.2.3` | {{< pgvers "19,18,17,16,15" >}} | `pgagent` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 4.2.3 3 | AVAIL PGDG 4.2.3 4 | AVAIL PGDG 4.2.3 4 | AVAIL PGDG 4.2.3 4 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 4.2.3 3 | AVAIL PGDG 4.2.3 4 | AVAIL PGDG 4.2.3 4 | AVAIL PGDG 4.2.3 4 |
| el9.x86_64 | AVAIL PGDG 4.2.3 3 | AVAIL PGDG 4.2.3 5 | AVAIL PGDG 4.2.3 6 | AVAIL PGDG 4.2.3 6 | AVAIL PGDG 4.2.3 6 |
| el9.aarch64 | AVAIL PGDG 4.2.3 3 | AVAIL PGDG 4.2.3 5 | AVAIL PGDG 4.2.3 6 | AVAIL PGDG 4.2.3 6 | AVAIL PGDG 4.2.3 6 |
| el10.x86_64 | AVAIL PGDG 4.2.3 3 | AVAIL PGDG 4.2.3 5 | AVAIL PGDG 4.2.3 5 | AVAIL PGDG 4.2.3 5 | AVAIL PGDG 4.2.3 5 |
| el10.aarch64 | AVAIL PGDG 4.2.3 3 | AVAIL PGDG 4.2.3 5 | AVAIL PGDG 4.2.3 5 | AVAIL PGDG 4.2.3 5 | AVAIL PGDG 4.2.3 5 |
| d12.x86_64 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 |
| d12.aarch64 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 |
| d13.x86_64 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 |
| d13.aarch64 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 |
| u22.x86_64 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 |
| u22.aarch64 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 |
| u24.x86_64 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 |
| u24.aarch64 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 |
| u26.x86_64 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 |
| u26.aarch64 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 |
@ el9.x86_64 19 pgagent_19 pgagent_19-4.2.3-14PGDG.rhel9.9.x86_64.rpm pgdg 4.2.3 123.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgagent_19-4.2.3-14PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pgagent_19 pgagent_19-4.2.3-14PGDG.rhel9.8.x86_64.rpm pgdg 4.2.3 123.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgagent_19-4.2.3-14PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pgagent_19 pgagent_19-4.2.3-14PGDG.rhel9.7.x86_64.rpm pgdg 4.2.3 124.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgagent_19-4.2.3-14PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 pgagent_19 pgagent_19-4.2.3-14PGDG.rhel9.9.aarch64.rpm pgdg 4.2.3 120.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgagent_19-4.2.3-14PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pgagent_19 pgagent_19-4.2.3-14PGDG.rhel9.8.aarch64.rpm pgdg 4.2.3 120.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgagent_19-4.2.3-14PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pgagent_19 pgagent_19-4.2.3-14PGDG.rhel9.7.aarch64.rpm pgdg 4.2.3 120.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgagent_19-4.2.3-14PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 pgagent_19 pgagent_19-4.2.3-14PGDG.rhel10.3.x86_64.rpm pgdg 4.2.3 127.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgagent_19-4.2.3-14PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pgagent_19 pgagent_19-4.2.3-14PGDG.rhel10.2.x86_64.rpm pgdg 4.2.3 128.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgagent_19-4.2.3-14PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pgagent_19 pgagent_19-4.2.3-14PGDG.rhel10.1.x86_64.rpm pgdg 4.2.3 128.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgagent_19-4.2.3-14PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 pgagent_19 pgagent_19-4.2.3-14PGDG.rhel10.3.aarch64.rpm pgdg 4.2.3 117.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgagent_19-4.2.3-14PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pgagent_19 pgagent_19-4.2.3-14PGDG.rhel10.2.aarch64.rpm pgdg 4.2.3 118.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgagent_19-4.2.3-14PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pgagent_19 pgagent_19-4.2.3-14PGDG.rhel10.1.aarch64.rpm pgdg 4.2.3 118.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgagent_19-4.2.3-14PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 pgagent pgagent_4.2.3-6.pgdg12+1_amd64.deb pgdg 4.2.3 95.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg12+1_amd64.deb
@ d12.x86_64 19 pgagent pgagent_4.2.3-5.pgdg12+1_amd64.deb pgdg 4.2.3 95.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg12+1_amd64.deb
@ d12.aarch64 19 pgagent pgagent_4.2.3-6.pgdg12+1_arm64.deb pgdg 4.2.3 86.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg12+1_arm64.deb
@ d12.aarch64 19 pgagent pgagent_4.2.3-5.pgdg12+1_arm64.deb pgdg 4.2.3 85.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg12+1_arm64.deb
@ d13.x86_64 19 pgagent pgagent_4.2.3-6.pgdg13+1_amd64.deb pgdg 4.2.3 102.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg13+1_amd64.deb
@ d13.x86_64 19 pgagent pgagent_4.2.3-5.pgdg13+1_amd64.deb pgdg 4.2.3 102.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg13+1_amd64.deb
@ d13.aarch64 19 pgagent pgagent_4.2.3-6.pgdg13+1_arm64.deb pgdg 4.2.3 90.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg13+1_arm64.deb
@ d13.aarch64 19 pgagent pgagent_4.2.3-5.pgdg13+1_arm64.deb pgdg 4.2.3 90.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg13+1_arm64.deb
@ u22.x86_64 19 pgagent pgagent_4.2.3-6.pgdg22.04+1_amd64.deb pgdg 4.2.3 87.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 pgagent pgagent_4.2.3-5.pgdg22.04+1_amd64.deb pgdg 4.2.3 87.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg22.04+1_amd64.deb
@ u22.aarch64 19 pgagent pgagent_4.2.3-6.pgdg22.04+1_arm64.deb pgdg 4.2.3 79.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 pgagent pgagent_4.2.3-5.pgdg22.04+1_arm64.deb pgdg 4.2.3 79.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg22.04+1_arm64.deb
@ u24.x86_64 19 pgagent pgagent_4.2.3-6.pgdg24.04+1_amd64.deb pgdg 4.2.3 88.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 pgagent pgagent_4.2.3-5.pgdg24.04+1_amd64.deb pgdg 4.2.3 87.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg24.04+1_amd64.deb
@ u24.aarch64 19 pgagent pgagent_4.2.3-6.pgdg24.04+1_arm64.deb pgdg 4.2.3 79.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 pgagent pgagent_4.2.3-5.pgdg24.04+1_arm64.deb pgdg 4.2.3 78.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg24.04+1_arm64.deb
@ u26.x86_64 19 pgagent pgagent_4.2.3-6.pgdg26.04+1_amd64.deb pgdg 4.2.3 91.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 pgagent pgagent_4.2.3-5.pgdg26.04+1_amd64.deb pgdg 4.2.3 92.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg26.04+1_amd64.deb
@ u26.aarch64 19 pgagent pgagent_4.2.3-6.pgdg26.04+1_arm64.deb pgdg 4.2.3 78.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 pgagent pgagent_4.2.3-5.pgdg26.04+1_arm64.deb pgdg 4.2.3 79.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg26.04+1_arm64.deb
@ el8.x86_64 18 pgagent_18 pgagent_18-4.2.3-14PGDG.rhel8.10.x86_64.rpm pgdg 4.2.3 137.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgagent_18-4.2.3-14PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgagent_18 pgagent_18-4.2.3-13PGDG.rhel8.10.x86_64.rpm pgdg 4.2.3 137.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgagent_18-4.2.3-13PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgagent_18 pgagent_18-4.2.3-1PGDG.rhel8.x86_64.rpm pgdg 4.2.3 135.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgagent_18-4.2.3-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 pgagent_18 pgagent_18-4.2.3-14PGDG.rhel8.10.aarch64.rpm pgdg 4.2.3 131.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgagent_18-4.2.3-14PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgagent_18 pgagent_18-4.2.3-13PGDG.rhel8.10.aarch64.rpm pgdg 4.2.3 131.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgagent_18-4.2.3-13PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgagent_18 pgagent_18-4.2.3-1PGDG.rhel8.aarch64.rpm pgdg 4.2.3 129.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgagent_18-4.2.3-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 pgagent_18 pgagent_18-4.2.3-14PGDG.rhel9.9.x86_64.rpm pgdg 4.2.3 123.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgagent_18-4.2.3-14PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pgagent_18 pgagent_18-4.2.3-13PGDG.rhel9.8.x86_64.rpm pgdg 4.2.3 123.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgagent_18-4.2.3-13PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgagent_18 pgagent_18-4.2.3-13PGDG.rhel9.7.x86_64.rpm pgdg 4.2.3 123.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgagent_18-4.2.3-13PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgagent_18 pgagent_18-4.2.3-9PGDG.rhel9.8.x86_64.rpm pgdg 4.2.3 122.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgagent_18-4.2.3-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgagent_18 pgagent_18-4.2.3-1PGDG.rhel9.x86_64.rpm pgdg 4.2.3 121.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgagent_18-4.2.3-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 pgagent_18 pgagent_18-4.2.3-14PGDG.rhel9.9.aarch64.rpm pgdg 4.2.3 120.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgagent_18-4.2.3-14PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pgagent_18 pgagent_18-4.2.3-13PGDG.rhel9.8.aarch64.rpm pgdg 4.2.3 119.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgagent_18-4.2.3-13PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgagent_18 pgagent_18-4.2.3-13PGDG.rhel9.7.aarch64.rpm pgdg 4.2.3 119.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgagent_18-4.2.3-13PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgagent_18 pgagent_18-4.2.3-9PGDG.rhel9.8.aarch64.rpm pgdg 4.2.3 118.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgagent_18-4.2.3-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgagent_18 pgagent_18-4.2.3-1PGDG.rhel9.aarch64.rpm pgdg 4.2.3 117.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgagent_18-4.2.3-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 pgagent_18 pgagent_18-4.2.3-14PGDG.rhel10.3.x86_64.rpm pgdg 4.2.3 127.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgagent_18-4.2.3-14PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pgagent_18 pgagent_18-4.2.3-13PGDG.rhel10.2.x86_64.rpm pgdg 4.2.3 128.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgagent_18-4.2.3-13PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgagent_18 pgagent_18-4.2.3-13PGDG.rhel10.1.x86_64.rpm pgdg 4.2.3 128.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgagent_18-4.2.3-13PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgagent_18 pgagent_18-4.2.3-9PGDG.rhel10.2.x86_64.rpm pgdg 4.2.3 127.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgagent_18-4.2.3-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgagent_18 pgagent_18-4.2.3-1PGDG.rhel10.x86_64.rpm pgdg 4.2.3 126.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgagent_18-4.2.3-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 pgagent_18 pgagent_18-4.2.3-14PGDG.rhel10.3.aarch64.rpm pgdg 4.2.3 117.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgagent_18-4.2.3-14PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pgagent_18 pgagent_18-4.2.3-13PGDG.rhel10.2.aarch64.rpm pgdg 4.2.3 118.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgagent_18-4.2.3-13PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgagent_18 pgagent_18-4.2.3-13PGDG.rhel10.1.aarch64.rpm pgdg 4.2.3 118.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgagent_18-4.2.3-13PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgagent_18 pgagent_18-4.2.3-9PGDG.rhel10.2.aarch64.rpm pgdg 4.2.3 117.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgagent_18-4.2.3-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgagent_18 pgagent_18-4.2.3-1PGDG.rhel10.aarch64.rpm pgdg 4.2.3 116.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgagent_18-4.2.3-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 pgagent pgagent_4.2.3-6.pgdg12+1_amd64.deb pgdg 4.2.3 95.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg12+1_amd64.deb
@ d12.x86_64 18 pgagent pgagent_4.2.3-5.pgdg12+1_amd64.deb pgdg 4.2.3 95.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg12+1_amd64.deb
@ d12.aarch64 18 pgagent pgagent_4.2.3-6.pgdg12+1_arm64.deb pgdg 4.2.3 86.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg12+1_arm64.deb
@ d12.aarch64 18 pgagent pgagent_4.2.3-5.pgdg12+1_arm64.deb pgdg 4.2.3 85.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg12+1_arm64.deb
@ d13.x86_64 18 pgagent pgagent_4.2.3-6.pgdg13+1_amd64.deb pgdg 4.2.3 102.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg13+1_amd64.deb
@ d13.x86_64 18 pgagent pgagent_4.2.3-5.pgdg13+1_amd64.deb pgdg 4.2.3 102.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg13+1_amd64.deb
@ d13.aarch64 18 pgagent pgagent_4.2.3-6.pgdg13+1_arm64.deb pgdg 4.2.3 90.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg13+1_arm64.deb
@ d13.aarch64 18 pgagent pgagent_4.2.3-5.pgdg13+1_arm64.deb pgdg 4.2.3 90.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg13+1_arm64.deb
@ u22.x86_64 18 pgagent pgagent_4.2.3-6.pgdg22.04+1_amd64.deb pgdg 4.2.3 87.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 pgagent pgagent_4.2.3-5.pgdg22.04+1_amd64.deb pgdg 4.2.3 87.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 pgagent pgagent_4.2.3-6.pgdg22.04+1_arm64.deb pgdg 4.2.3 79.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 pgagent pgagent_4.2.3-5.pgdg22.04+1_arm64.deb pgdg 4.2.3 79.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 pgagent pgagent_4.2.3-6.pgdg24.04+1_amd64.deb pgdg 4.2.3 88.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 pgagent pgagent_4.2.3-5.pgdg24.04+1_amd64.deb pgdg 4.2.3 87.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 pgagent pgagent_4.2.3-6.pgdg24.04+1_arm64.deb pgdg 4.2.3 79.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 pgagent pgagent_4.2.3-5.pgdg24.04+1_arm64.deb pgdg 4.2.3 78.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 pgagent pgagent_4.2.3-6.pgdg26.04+1_amd64.deb pgdg 4.2.3 91.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 pgagent pgagent_4.2.3-5.pgdg26.04+1_amd64.deb pgdg 4.2.3 92.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 pgagent pgagent_4.2.3-6.pgdg26.04+1_arm64.deb pgdg 4.2.3 78.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 pgagent pgagent_4.2.3-5.pgdg26.04+1_arm64.deb pgdg 4.2.3 79.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 pgagent_17 pgagent_17-4.2.3-14PGDG.rhel8.10.x86_64.rpm pgdg 4.2.3 137.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgagent_17-4.2.3-14PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgagent_17 pgagent_17-4.2.3-13PGDG.rhel8.10.x86_64.rpm pgdg 4.2.3 137.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgagent_17-4.2.3-13PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgagent_17 pgagent_17-4.2.3-1PGDG.rhel8.x86_64.rpm pgdg 4.2.3 135.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgagent_17-4.2.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pgagent_17 pgagent_17-4.2.2-5PGDG.rhel8.x86_64.rpm pgdg 4.2.2 133.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgagent_17-4.2.2-5PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pgagent_17 pgagent_17-4.2.3-14PGDG.rhel8.10.aarch64.rpm pgdg 4.2.3 131.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgagent_17-4.2.3-14PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgagent_17 pgagent_17-4.2.3-13PGDG.rhel8.10.aarch64.rpm pgdg 4.2.3 131.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgagent_17-4.2.3-13PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgagent_17 pgagent_17-4.2.3-1PGDG.rhel8.aarch64.rpm pgdg 4.2.3 129.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgagent_17-4.2.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pgagent_17 pgagent_17-4.2.2-5PGDG.rhel8.aarch64.rpm pgdg 4.2.2 128.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgagent_17-4.2.2-5PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pgagent_17 pgagent_17-4.2.3-14PGDG.rhel9.9.x86_64.rpm pgdg 4.2.3 124.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgagent_17-4.2.3-14PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pgagent_17 pgagent_17-4.2.3-13PGDG.rhel9.8.x86_64.rpm pgdg 4.2.3 123.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgagent_17-4.2.3-13PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgagent_17 pgagent_17-4.2.3-13PGDG.rhel9.7.x86_64.rpm pgdg 4.2.3 123.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgagent_17-4.2.3-13PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgagent_17 pgagent_17-4.2.3-9PGDG.rhel9.8.x86_64.rpm pgdg 4.2.3 122.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgagent_17-4.2.3-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgagent_17 pgagent_17-4.2.3-1PGDG.rhel9.x86_64.rpm pgdg 4.2.3 121.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgagent_17-4.2.3-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 pgagent_17 pgagent_17-4.2.2-5PGDG.rhel9.x86_64.rpm pgdg 4.2.2 120.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgagent_17-4.2.2-5PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pgagent_17 pgagent_17-4.2.3-14PGDG.rhel9.9.aarch64.rpm pgdg 4.2.3 120.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgagent_17-4.2.3-14PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pgagent_17 pgagent_17-4.2.3-13PGDG.rhel9.8.aarch64.rpm pgdg 4.2.3 119.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgagent_17-4.2.3-13PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgagent_17 pgagent_17-4.2.3-13PGDG.rhel9.7.aarch64.rpm pgdg 4.2.3 119.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgagent_17-4.2.3-13PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgagent_17 pgagent_17-4.2.3-9PGDG.rhel9.8.aarch64.rpm pgdg 4.2.3 118.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgagent_17-4.2.3-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgagent_17 pgagent_17-4.2.3-1PGDG.rhel9.aarch64.rpm pgdg 4.2.3 118.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgagent_17-4.2.3-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 pgagent_17 pgagent_17-4.2.2-5PGDG.rhel9.aarch64.rpm pgdg 4.2.2 116.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgagent_17-4.2.2-5PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pgagent_17 pgagent_17-4.2.3-14PGDG.rhel10.3.x86_64.rpm pgdg 4.2.3 127.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgagent_17-4.2.3-14PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pgagent_17 pgagent_17-4.2.3-13PGDG.rhel10.2.x86_64.rpm pgdg 4.2.3 128.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgagent_17-4.2.3-13PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgagent_17 pgagent_17-4.2.3-13PGDG.rhel10.1.x86_64.rpm pgdg 4.2.3 128.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgagent_17-4.2.3-13PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgagent_17 pgagent_17-4.2.3-9PGDG.rhel10.2.x86_64.rpm pgdg 4.2.3 127.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgagent_17-4.2.3-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgagent_17 pgagent_17-4.2.3-1PGDG.rhel10.x86_64.rpm pgdg 4.2.3 126.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgagent_17-4.2.3-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pgagent_17 pgagent_17-4.2.3-14PGDG.rhel10.3.aarch64.rpm pgdg 4.2.3 117.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgagent_17-4.2.3-14PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pgagent_17 pgagent_17-4.2.3-13PGDG.rhel10.2.aarch64.rpm pgdg 4.2.3 118.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgagent_17-4.2.3-13PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgagent_17 pgagent_17-4.2.3-13PGDG.rhel10.1.aarch64.rpm pgdg 4.2.3 118.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgagent_17-4.2.3-13PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgagent_17 pgagent_17-4.2.3-9PGDG.rhel10.2.aarch64.rpm pgdg 4.2.3 117.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgagent_17-4.2.3-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgagent_17 pgagent_17-4.2.3-1PGDG.rhel10.aarch64.rpm pgdg 4.2.3 116.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgagent_17-4.2.3-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 pgagent pgagent_4.2.3-6.pgdg12+1_amd64.deb pgdg 4.2.3 95.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg12+1_amd64.deb
@ d12.x86_64 17 pgagent pgagent_4.2.3-5.pgdg12+1_amd64.deb pgdg 4.2.3 95.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg12+1_amd64.deb
@ d12.aarch64 17 pgagent pgagent_4.2.3-6.pgdg12+1_arm64.deb pgdg 4.2.3 86.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg12+1_arm64.deb
@ d12.aarch64 17 pgagent pgagent_4.2.3-5.pgdg12+1_arm64.deb pgdg 4.2.3 85.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg12+1_arm64.deb
@ d13.x86_64 17 pgagent pgagent_4.2.3-6.pgdg13+1_amd64.deb pgdg 4.2.3 102.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg13+1_amd64.deb
@ d13.x86_64 17 pgagent pgagent_4.2.3-5.pgdg13+1_amd64.deb pgdg 4.2.3 102.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg13+1_amd64.deb
@ d13.aarch64 17 pgagent pgagent_4.2.3-6.pgdg13+1_arm64.deb pgdg 4.2.3 90.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg13+1_arm64.deb
@ d13.aarch64 17 pgagent pgagent_4.2.3-5.pgdg13+1_arm64.deb pgdg 4.2.3 90.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg13+1_arm64.deb
@ u22.x86_64 17 pgagent pgagent_4.2.3-6.pgdg22.04+1_amd64.deb pgdg 4.2.3 87.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 pgagent pgagent_4.2.3-5.pgdg22.04+1_amd64.deb pgdg 4.2.3 87.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 pgagent pgagent_4.2.3-6.pgdg22.04+1_arm64.deb pgdg 4.2.3 79.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 pgagent pgagent_4.2.3-5.pgdg22.04+1_arm64.deb pgdg 4.2.3 79.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 pgagent pgagent_4.2.3-6.pgdg24.04+1_amd64.deb pgdg 4.2.3 88.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 pgagent pgagent_4.2.3-5.pgdg24.04+1_amd64.deb pgdg 4.2.3 87.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 pgagent pgagent_4.2.3-6.pgdg24.04+1_arm64.deb pgdg 4.2.3 79.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 pgagent pgagent_4.2.3-5.pgdg24.04+1_arm64.deb pgdg 4.2.3 78.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 pgagent pgagent_4.2.3-6.pgdg26.04+1_amd64.deb pgdg 4.2.3 91.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 pgagent pgagent_4.2.3-5.pgdg26.04+1_amd64.deb pgdg 4.2.3 92.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 pgagent pgagent_4.2.3-6.pgdg26.04+1_arm64.deb pgdg 4.2.3 78.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 pgagent pgagent_4.2.3-5.pgdg26.04+1_arm64.deb pgdg 4.2.3 79.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 pgagent_16 pgagent_16-4.2.3-14PGDG.rhel8.10.x86_64.rpm pgdg 4.2.3 138.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgagent_16-4.2.3-14PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgagent_16 pgagent_16-4.2.3-13PGDG.rhel8.10.x86_64.rpm pgdg 4.2.3 137.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgagent_16-4.2.3-13PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgagent_16 pgagent_16-4.2.3-1PGDG.rhel8.x86_64.rpm pgdg 4.2.3 135.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgagent_16-4.2.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgagent_16 pgagent_16-4.2.2-3.rhel8.x86_64.rpm pgdg 4.2.2 133.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgagent_16-4.2.2-3.rhel8.x86_64.rpm
@ el8.aarch64 16 pgagent_16 pgagent_16-4.2.3-14PGDG.rhel8.10.aarch64.rpm pgdg 4.2.3 131.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgagent_16-4.2.3-14PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgagent_16 pgagent_16-4.2.3-13PGDG.rhel8.10.aarch64.rpm pgdg 4.2.3 131.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgagent_16-4.2.3-13PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgagent_16 pgagent_16-4.2.3-1PGDG.rhel8.aarch64.rpm pgdg 4.2.3 129.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgagent_16-4.2.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgagent_16 pgagent_16-4.2.2-3.rhel8.aarch64.rpm pgdg 4.2.2 127.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgagent_16-4.2.2-3.rhel8.aarch64.rpm
@ el9.x86_64 16 pgagent_16 pgagent_16-4.2.3-14PGDG.rhel9.9.x86_64.rpm pgdg 4.2.3 124.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgagent_16-4.2.3-14PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pgagent_16 pgagent_16-4.2.3-13PGDG.rhel9.8.x86_64.rpm pgdg 4.2.3 123.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgagent_16-4.2.3-13PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgagent_16 pgagent_16-4.2.3-13PGDG.rhel9.7.x86_64.rpm pgdg 4.2.3 123.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgagent_16-4.2.3-13PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgagent_16 pgagent_16-4.2.3-9PGDG.rhel9.8.x86_64.rpm pgdg 4.2.3 122.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgagent_16-4.2.3-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgagent_16 pgagent_16-4.2.3-1PGDG.rhel9.x86_64.rpm pgdg 4.2.3 122.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgagent_16-4.2.3-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pgagent_16 pgagent_16-4.2.2-3.rhel9.x86_64.rpm pgdg 4.2.2 120.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgagent_16-4.2.2-3.rhel9.x86_64.rpm
@ el9.aarch64 16 pgagent_16 pgagent_16-4.2.3-14PGDG.rhel9.9.aarch64.rpm pgdg 4.2.3 120.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgagent_16-4.2.3-14PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pgagent_16 pgagent_16-4.2.3-13PGDG.rhel9.8.aarch64.rpm pgdg 4.2.3 119.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgagent_16-4.2.3-13PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgagent_16 pgagent_16-4.2.3-13PGDG.rhel9.7.aarch64.rpm pgdg 4.2.3 119.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgagent_16-4.2.3-13PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgagent_16 pgagent_16-4.2.3-9PGDG.rhel9.8.aarch64.rpm pgdg 4.2.3 118.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgagent_16-4.2.3-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgagent_16 pgagent_16-4.2.3-1PGDG.rhel9.aarch64.rpm pgdg 4.2.3 118.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgagent_16-4.2.3-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pgagent_16 pgagent_16-4.2.2-3.rhel9.aarch64.rpm pgdg 4.2.2 116.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgagent_16-4.2.2-3.rhel9.aarch64.rpm
@ el10.x86_64 16 pgagent_16 pgagent_16-4.2.3-14PGDG.rhel10.3.x86_64.rpm pgdg 4.2.3 127.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgagent_16-4.2.3-14PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pgagent_16 pgagent_16-4.2.3-13PGDG.rhel10.2.x86_64.rpm pgdg 4.2.3 128.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgagent_16-4.2.3-13PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgagent_16 pgagent_16-4.2.3-13PGDG.rhel10.1.x86_64.rpm pgdg 4.2.3 128.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgagent_16-4.2.3-13PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgagent_16 pgagent_16-4.2.3-9PGDG.rhel10.2.x86_64.rpm pgdg 4.2.3 127.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgagent_16-4.2.3-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgagent_16 pgagent_16-4.2.3-1PGDG.rhel10.x86_64.rpm pgdg 4.2.3 126.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgagent_16-4.2.3-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pgagent_16 pgagent_16-4.2.3-14PGDG.rhel10.3.aarch64.rpm pgdg 4.2.3 117.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgagent_16-4.2.3-14PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pgagent_16 pgagent_16-4.2.3-13PGDG.rhel10.2.aarch64.rpm pgdg 4.2.3 118.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgagent_16-4.2.3-13PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgagent_16 pgagent_16-4.2.3-13PGDG.rhel10.1.aarch64.rpm pgdg 4.2.3 118.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgagent_16-4.2.3-13PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgagent_16 pgagent_16-4.2.3-9PGDG.rhel10.2.aarch64.rpm pgdg 4.2.3 117.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgagent_16-4.2.3-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgagent_16 pgagent_16-4.2.3-1PGDG.rhel10.aarch64.rpm pgdg 4.2.3 116.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgagent_16-4.2.3-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 pgagent pgagent_4.2.3-6.pgdg12+1_amd64.deb pgdg 4.2.3 95.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg12+1_amd64.deb
@ d12.x86_64 16 pgagent pgagent_4.2.3-5.pgdg12+1_amd64.deb pgdg 4.2.3 95.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg12+1_amd64.deb
@ d12.aarch64 16 pgagent pgagent_4.2.3-6.pgdg12+1_arm64.deb pgdg 4.2.3 86.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg12+1_arm64.deb
@ d12.aarch64 16 pgagent pgagent_4.2.3-5.pgdg12+1_arm64.deb pgdg 4.2.3 85.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg12+1_arm64.deb
@ d13.x86_64 16 pgagent pgagent_4.2.3-6.pgdg13+1_amd64.deb pgdg 4.2.3 102.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg13+1_amd64.deb
@ d13.x86_64 16 pgagent pgagent_4.2.3-5.pgdg13+1_amd64.deb pgdg 4.2.3 102.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg13+1_amd64.deb
@ d13.aarch64 16 pgagent pgagent_4.2.3-6.pgdg13+1_arm64.deb pgdg 4.2.3 90.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg13+1_arm64.deb
@ d13.aarch64 16 pgagent pgagent_4.2.3-5.pgdg13+1_arm64.deb pgdg 4.2.3 90.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg13+1_arm64.deb
@ u22.x86_64 16 pgagent pgagent_4.2.3-6.pgdg22.04+1_amd64.deb pgdg 4.2.3 87.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 pgagent pgagent_4.2.3-5.pgdg22.04+1_amd64.deb pgdg 4.2.3 87.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 pgagent pgagent_4.2.3-6.pgdg22.04+1_arm64.deb pgdg 4.2.3 79.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 pgagent pgagent_4.2.3-5.pgdg22.04+1_arm64.deb pgdg 4.2.3 79.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 pgagent pgagent_4.2.3-6.pgdg24.04+1_amd64.deb pgdg 4.2.3 88.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 pgagent pgagent_4.2.3-5.pgdg24.04+1_amd64.deb pgdg 4.2.3 87.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 pgagent pgagent_4.2.3-6.pgdg24.04+1_arm64.deb pgdg 4.2.3 79.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 pgagent pgagent_4.2.3-5.pgdg24.04+1_arm64.deb pgdg 4.2.3 78.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 pgagent pgagent_4.2.3-6.pgdg26.04+1_amd64.deb pgdg 4.2.3 91.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 pgagent pgagent_4.2.3-5.pgdg26.04+1_amd64.deb pgdg 4.2.3 92.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 pgagent pgagent_4.2.3-6.pgdg26.04+1_arm64.deb pgdg 4.2.3 78.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 pgagent pgagent_4.2.3-5.pgdg26.04+1_arm64.deb pgdg 4.2.3 79.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 pgagent_15 pgagent_15-4.2.3-14PGDG.rhel8.10.x86_64.rpm pgdg 4.2.3 138.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgagent_15-4.2.3-14PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgagent_15 pgagent_15-4.2.3-13PGDG.rhel8.10.x86_64.rpm pgdg 4.2.3 137.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgagent_15-4.2.3-13PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgagent_15 pgagent_15-4.2.3-1PGDG.rhel8.x86_64.rpm pgdg 4.2.3 135.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgagent_15-4.2.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgagent_15 pgagent_15-4.2.2-1.rhel8.x86_64.rpm pgdg 4.2.2 133.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgagent_15-4.2.2-1.rhel8.x86_64.rpm
@ el8.aarch64 15 pgagent_15 pgagent_15-4.2.3-14PGDG.rhel8.10.aarch64.rpm pgdg 4.2.3 131.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgagent_15-4.2.3-14PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgagent_15 pgagent_15-4.2.3-13PGDG.rhel8.10.aarch64.rpm pgdg 4.2.3 131.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgagent_15-4.2.3-13PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgagent_15 pgagent_15-4.2.3-1PGDG.rhel8.aarch64.rpm pgdg 4.2.3 129.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgagent_15-4.2.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgagent_15 pgagent_15-4.2.2-1.rhel8.aarch64.rpm pgdg 4.2.2 127.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgagent_15-4.2.2-1.rhel8.aarch64.rpm
@ el9.x86_64 15 pgagent_15 pgagent_15-4.2.3-14PGDG.rhel9.9.x86_64.rpm pgdg 4.2.3 123.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgagent_15-4.2.3-14PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pgagent_15 pgagent_15-4.2.3-13PGDG.rhel9.8.x86_64.rpm pgdg 4.2.3 123.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgagent_15-4.2.3-13PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgagent_15 pgagent_15-4.2.3-13PGDG.rhel9.7.x86_64.rpm pgdg 4.2.3 123.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgagent_15-4.2.3-13PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgagent_15 pgagent_15-4.2.3-9PGDG.rhel9.8.x86_64.rpm pgdg 4.2.3 122.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgagent_15-4.2.3-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgagent_15 pgagent_15-4.2.3-1PGDG.rhel9.x86_64.rpm pgdg 4.2.3 122.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgagent_15-4.2.3-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pgagent_15 pgagent_15-4.2.2-1.rhel9.x86_64.rpm pgdg 4.2.2 119.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgagent_15-4.2.2-1.rhel9.x86_64.rpm
@ el9.aarch64 15 pgagent_15 pgagent_15-4.2.3-14PGDG.rhel9.9.aarch64.rpm pgdg 4.2.3 120.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgagent_15-4.2.3-14PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pgagent_15 pgagent_15-4.2.3-13PGDG.rhel9.8.aarch64.rpm pgdg 4.2.3 119.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgagent_15-4.2.3-13PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgagent_15 pgagent_15-4.2.3-13PGDG.rhel9.7.aarch64.rpm pgdg 4.2.3 119.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgagent_15-4.2.3-13PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgagent_15 pgagent_15-4.2.3-9PGDG.rhel9.8.aarch64.rpm pgdg 4.2.3 118.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgagent_15-4.2.3-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgagent_15 pgagent_15-4.2.3-1PGDG.rhel9.aarch64.rpm pgdg 4.2.3 118.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgagent_15-4.2.3-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pgagent_15 pgagent_15-4.2.2-1.rhel9.aarch64.rpm pgdg 4.2.2 114.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgagent_15-4.2.2-1.rhel9.aarch64.rpm
@ el10.x86_64 15 pgagent_15 pgagent_15-4.2.3-14PGDG.rhel10.3.x86_64.rpm pgdg 4.2.3 127.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgagent_15-4.2.3-14PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pgagent_15 pgagent_15-4.2.3-13PGDG.rhel10.2.x86_64.rpm pgdg 4.2.3 128.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgagent_15-4.2.3-13PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgagent_15 pgagent_15-4.2.3-13PGDG.rhel10.1.x86_64.rpm pgdg 4.2.3 128.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgagent_15-4.2.3-13PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgagent_15 pgagent_15-4.2.3-9PGDG.rhel10.2.x86_64.rpm pgdg 4.2.3 127.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgagent_15-4.2.3-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgagent_15 pgagent_15-4.2.3-1PGDG.rhel10.x86_64.rpm pgdg 4.2.3 126.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgagent_15-4.2.3-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pgagent_15 pgagent_15-4.2.3-14PGDG.rhel10.3.aarch64.rpm pgdg 4.2.3 117.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgagent_15-4.2.3-14PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pgagent_15 pgagent_15-4.2.3-13PGDG.rhel10.2.aarch64.rpm pgdg 4.2.3 118.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgagent_15-4.2.3-13PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgagent_15 pgagent_15-4.2.3-13PGDG.rhel10.1.aarch64.rpm pgdg 4.2.3 118.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgagent_15-4.2.3-13PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgagent_15 pgagent_15-4.2.3-9PGDG.rhel10.2.aarch64.rpm pgdg 4.2.3 117.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgagent_15-4.2.3-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgagent_15 pgagent_15-4.2.3-1PGDG.rhel10.aarch64.rpm pgdg 4.2.3 116.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgagent_15-4.2.3-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 pgagent pgagent_4.2.3-6.pgdg12+1_amd64.deb pgdg 4.2.3 95.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg12+1_amd64.deb
@ d12.x86_64 15 pgagent pgagent_4.2.3-5.pgdg12+1_amd64.deb pgdg 4.2.3 95.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg12+1_amd64.deb
@ d12.aarch64 15 pgagent pgagent_4.2.3-6.pgdg12+1_arm64.deb pgdg 4.2.3 86.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg12+1_arm64.deb
@ d12.aarch64 15 pgagent pgagent_4.2.3-5.pgdg12+1_arm64.deb pgdg 4.2.3 85.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg12+1_arm64.deb
@ d13.x86_64 15 pgagent pgagent_4.2.3-6.pgdg13+1_amd64.deb pgdg 4.2.3 102.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg13+1_amd64.deb
@ d13.x86_64 15 pgagent pgagent_4.2.3-5.pgdg13+1_amd64.deb pgdg 4.2.3 102.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg13+1_amd64.deb
@ d13.aarch64 15 pgagent pgagent_4.2.3-6.pgdg13+1_arm64.deb pgdg 4.2.3 90.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg13+1_arm64.deb
@ d13.aarch64 15 pgagent pgagent_4.2.3-5.pgdg13+1_arm64.deb pgdg 4.2.3 90.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg13+1_arm64.deb
@ u22.x86_64 15 pgagent pgagent_4.2.3-6.pgdg22.04+1_amd64.deb pgdg 4.2.3 87.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 pgagent pgagent_4.2.3-5.pgdg22.04+1_amd64.deb pgdg 4.2.3 87.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 pgagent pgagent_4.2.3-6.pgdg22.04+1_arm64.deb pgdg 4.2.3 79.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 pgagent pgagent_4.2.3-5.pgdg22.04+1_arm64.deb pgdg 4.2.3 79.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 pgagent pgagent_4.2.3-6.pgdg24.04+1_amd64.deb pgdg 4.2.3 88.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 pgagent pgagent_4.2.3-5.pgdg24.04+1_amd64.deb pgdg 4.2.3 87.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 pgagent pgagent_4.2.3-6.pgdg24.04+1_arm64.deb pgdg 4.2.3 79.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 pgagent pgagent_4.2.3-5.pgdg24.04+1_arm64.deb pgdg 4.2.3 78.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 pgagent pgagent_4.2.3-6.pgdg26.04+1_amd64.deb pgdg 4.2.3 91.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 pgagent pgagent_4.2.3-5.pgdg26.04+1_amd64.deb pgdg 4.2.3 92.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 pgagent pgagent_4.2.3-6.pgdg26.04+1_arm64.deb pgdg 4.2.3 78.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 pgagent pgagent_4.2.3-5.pgdg26.04+1_arm64.deb pgdg 4.2.3 79.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}


## 安装

您可以直接安装 `pgagent` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 仓库已经添加并启用：

```bash
pig repo add pgdg -u          # 添加 PGDG 仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pgagent
```

```bash {tab="pig" value="pig"}
pig ext install -y pgagent -v 19  # PG 19
pig ext install -y pgagent -v 18  # PG 18
pig ext install -y pgagent -v 17  # PG 17
pig ext install -y pgagent -v 16  # PG 16
pig ext install -y pgagent -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgagent_19       # PG 19
dnf install -y pgagent_18       # PG 18
dnf install -y pgagent_17       # PG 17
dnf install -y pgagent_16       # PG 16
dnf install -y pgagent_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y pgagent   # PG 19
apt install -y pgagent   # PG 18
apt install -y pgagent   # PG 17
apt install -y pgagent   # PG 16
apt install -y pgagent   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "pgagent";
```




## 用法

> [pgagent: PostgreSQL 作业调度器](https://www.pgadmin.org/docs/pgadmin4/development/pgagent.html)

pgAgent 是 PostgreSQL 的作业调度代理，能够在复杂的调度计划上运行多步骤的批处理/Shell 脚本和 SQL 任务。它以守护进程方式运行，并将作业定义存储在数据库中。

### 核心概念

- **作业（Job）**：包含一个或多个步骤和调度计划的可调度命名单元
- **步骤（Step）**：作业中的单个操作（SQL 脚本或 OS 批处理/Shell 命令）
- **调度（Schedule）**：定义作业何时运行，具有类似 cron 的灵活性

### 通过 SQL 管理作业

pgAgent 将其配置存储在 `pgagent` 模式中。作业可以通过 pgAdmin 或直接通过 SQL 管理。

```sql
-- 查看所有作业
SELECT jobid, jobname, jobenabled, jobdesc
FROM pgagent.pga_job;

-- 查看作业步骤
SELECT jstid, jstjobid, jstname, jstenabled, jstkind, jstcode
FROM pgagent.pga_jobstep;

-- 查看作业调度
SELECT jscid, jscjobid, jscname, jscenabled,
       jscstart, jscend, jscminutes, jschours,
       jscweekdays, jscmonthdays, jscmonths
FROM pgagent.pga_schedule;

-- 查看作业执行日志
SELECT * FROM pgagent.pga_joblog
WHERE jlgjobid = 1 ORDER BY jlgstart DESC;

-- 查看步骤执行日志
SELECT * FROM pgagent.pga_jobsteplog
WHERE jsljlgid IN (SELECT jlgid FROM pgagent.pga_joblog WHERE jlgjobid = 1)
ORDER BY jslstart DESC;
```

### 步骤类型

| 类型 | 描述 |
|------|-------------|
| `s` | 针对数据库执行的 SQL 脚本 |
| `b` | 在操作系统上执行的批处理/Shell 命令 |

### 调度字段

| 字段 | 描述 |
|-------|-------------|
| `jscstart` / `jscend` | 调度的有效日期范围 |
| `jscminutes` | 布尔数组[60]：在哪些分钟运行 |
| `jschours` | 布尔数组[24]：在哪些小时运行 |
| `jscweekdays` | 布尔数组[7]：在一周的哪几天运行 |
| `jscmonthdays` | 布尔数组[32]：在一月的哪几天运行 |
| `jscmonths` | 布尔数组[12]：在哪些月份运行 |

### 安全性

pgAgent 守护进程使用存储的连接字符串连接到数据库。只有数据库超级用户或被授予 `pgagent` 模式表适当权限的用户才能管理作业。
