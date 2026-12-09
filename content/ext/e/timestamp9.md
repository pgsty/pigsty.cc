---
title: "timestamp9"
linkTitle: "timestamp9"
description: "纳秒分辨率时间戳"
weight: 3900
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/optiver/timestamp9">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">optiver/timestamp9</div>
    <div class="ext-card__desc">https://github.com/optiver/timestamp9</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/timestamp9-timestamp9-1.4.0.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">timestamp9-timestamp9-1.4.0.tar.gz</div>
    <div class="ext-card__desc">timestamp9-timestamp9-1.4.0.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`timestamp9`**](/ext/e/timestamp9) | `1.4.0` | <a class="ext-badge ext-badge--cate type" href="/ext/cate/type">TYPE</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 3900  | [**`timestamp9`**](/ext/e/timestamp9) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`pgcalendar`](/ext/e/pgcalendar) [`pg_rrule`](/ext/e/pg_rrule) [`pg_duration`](/ext/e/pg_duration) [`pg_bikram_sambat`](/ext/e/pg_bikram_sambat) [`pg_when`](/ext/e/pg_when) [`cron_utils`](/ext/e/cron_utils) [`pg_cron`](/ext/e/pg_cron) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#type) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.4.0` | {{< pgvers "19,18,17,16,15" >}} | `timestamp9` | - |
| [**RPM**](/ext/rpm#type) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.4.0` | {{< pgvers "19,18,17,16,15" >}} | `timestamp9_$v` | - |
| [**DEB**](/ext/deb#type) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.4.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-timestamp9` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 1.4.0 2 | AVAIL PGDG 1.4.0 2 | AVAIL PGDG 1.4.0 2 | AVAIL PGDG 1.4.0 3 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 1.4.0 2 | AVAIL PGDG 1.4.0 2 | AVAIL PGDG 1.4.0 2 | AVAIL PGDG 1.4.0 3 |
| el9.x86_64 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 5 | AVAIL PGDG 1.4.0 5 | AVAIL PGDG 1.4.0 5 | AVAIL PGDG 1.4.0 6 |
| el9.aarch64 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 5 | AVAIL PGDG 1.4.0 5 | AVAIL PGDG 1.4.0 5 | AVAIL PGDG 1.4.0 6 |
| el10.x86_64 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 5 | AVAIL PGDG 1.4.0 5 | AVAIL PGDG 1.4.0 5 | AVAIL PGDG 1.4.0 5 |
| el10.aarch64 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 4 | AVAIL PGDG 1.4.0 4 | AVAIL PGDG 1.4.0 4 | AVAIL PGDG 1.4.0 4 |
| d12.x86_64 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 |
| d12.aarch64 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 |
| d13.x86_64 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 |
| d13.aarch64 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 |
| u22.x86_64 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 |
| u22.aarch64 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 |
| u24.x86_64 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 |
| u24.aarch64 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 |
| u26.x86_64 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 |
| u26.aarch64 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 |
@ el9.x86_64 19 timestamp9_19 timestamp9_19-1.4.0-7PGDG.rhel9.9.x86_64.rpm pgdg 1.4.0 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/timestamp9_19-1.4.0-7PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 timestamp9_19 timestamp9_19-1.4.0-7PGDG.rhel9.8.x86_64.rpm pgdg 1.4.0 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/timestamp9_19-1.4.0-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 timestamp9_19 timestamp9_19-1.4.0-7PGDG.rhel9.7.x86_64.rpm pgdg 1.4.0 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/timestamp9_19-1.4.0-7PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 timestamp9_19 timestamp9_19-1.4.0-7PGDG.rhel9.9.aarch64.rpm pgdg 1.4.0 17.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/timestamp9_19-1.4.0-7PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 timestamp9_19 timestamp9_19-1.4.0-7PGDG.rhel9.8.aarch64.rpm pgdg 1.4.0 17.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/timestamp9_19-1.4.0-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 timestamp9_19 timestamp9_19-1.4.0-7PGDG.rhel9.7.aarch64.rpm pgdg 1.4.0 17.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/timestamp9_19-1.4.0-7PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 timestamp9_19 timestamp9_19-1.4.0-7PGDG.rhel10.3.x86_64.rpm pgdg 1.4.0 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/timestamp9_19-1.4.0-7PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 timestamp9_19 timestamp9_19-1.4.0-7PGDG.rhel10.2.x86_64.rpm pgdg 1.4.0 18.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/timestamp9_19-1.4.0-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 timestamp9_19 timestamp9_19-1.4.0-7PGDG.rhel10.1.x86_64.rpm pgdg 1.4.0 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/timestamp9_19-1.4.0-7PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 timestamp9_19 timestamp9_19-1.4.0-7PGDG.rhel10.3.aarch64.rpm pgdg 1.4.0 18.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/timestamp9_19-1.4.0-7PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 timestamp9_19 timestamp9_19-1.4.0-7PGDG.rhel10.2.aarch64.rpm pgdg 1.4.0 18.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/timestamp9_19-1.4.0-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 timestamp9_19 timestamp9_19-1.4.0-7PGDG.rhel10.1.aarch64.rpm pgdg 1.4.0 18.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/timestamp9_19-1.4.0-7PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-3.pgdg12+1_amd64.deb pgdg 1.4.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-3.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg12+2_amd64.deb pgdg 1.4.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg12+2_amd64.deb
@ d12.x86_64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg12+1_amd64.deb pgdg 1.4.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg12+1_amd64.deb
@ d12.aarch64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-3.pgdg12+1_arm64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-3.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg12+2_arm64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg12+2_arm64.deb
@ d12.aarch64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg12+1_arm64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg12+1_arm64.deb
@ d13.x86_64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-3.pgdg13+1_amd64.deb pgdg 1.4.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-3.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg13+2_amd64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg13+2_amd64.deb
@ d13.x86_64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg13+1_amd64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg13+1_amd64.deb
@ d13.aarch64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-3.pgdg13+1_arm64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-3.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg13+2_arm64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg13+2_arm64.deb
@ d13.aarch64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg13+1_arm64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg13+1_arm64.deb
@ u22.x86_64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-3.pgdg22.04+1_amd64.deb pgdg 1.4.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg22.04+2_amd64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg22.04+1_amd64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-3.pgdg22.04+1_arm64.deb pgdg 1.4.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg22.04+2_arm64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg22.04+1_arm64.deb pgdg 1.4.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-3.pgdg24.04+1_amd64.deb pgdg 1.4.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg24.04+2_amd64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg24.04+1_amd64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-3.pgdg24.04+1_arm64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg24.04+2_arm64.deb pgdg 1.4.0 10.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg24.04+1_arm64.deb pgdg 1.4.0 10.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-3.pgdg26.04+1_amd64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg26.04+2_amd64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg26.04+1_amd64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-3.pgdg26.04+1_arm64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg26.04+2_arm64.deb pgdg 1.4.0 10.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg26.04+1_arm64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg26.04+1_arm64.deb
@ el8.x86_64 18 timestamp9_18 timestamp9_18-1.4.0-7PGDG.rhel8.10.x86_64.rpm pgdg 1.4.0 18.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/timestamp9_18-1.4.0-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 timestamp9_18 timestamp9_18-1.4.0-3PGDG.rhel8.x86_64.rpm pgdg 1.4.0 17.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/timestamp9_18-1.4.0-3PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 timestamp9_18 timestamp9_18-1.4.0-7PGDG.rhel8.10.aarch64.rpm pgdg 1.4.0 17.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/timestamp9_18-1.4.0-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 timestamp9_18 timestamp9_18-1.4.0-3PGDG.rhel8.aarch64.rpm pgdg 1.4.0 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/timestamp9_18-1.4.0-3PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 timestamp9_18 timestamp9_18-1.4.0-7PGDG.rhel9.9.x86_64.rpm pgdg 1.4.0 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/timestamp9_18-1.4.0-7PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 timestamp9_18 timestamp9_18-1.4.0-7PGDG.rhel9.8.x86_64.rpm pgdg 1.4.0 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/timestamp9_18-1.4.0-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 timestamp9_18 timestamp9_18-1.4.0-7PGDG.rhel9.7.x86_64.rpm pgdg 1.4.0 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/timestamp9_18-1.4.0-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 timestamp9_18 timestamp9_18-1.4.0-4PGDG.rhel9.8.x86_64.rpm pgdg 1.4.0 17.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/timestamp9_18-1.4.0-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 timestamp9_18 timestamp9_18-1.4.0-3PGDG.rhel9.x86_64.rpm pgdg 1.4.0 17.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/timestamp9_18-1.4.0-3PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 timestamp9_18 timestamp9_18-1.4.0-7PGDG.rhel9.9.aarch64.rpm pgdg 1.4.0 17.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/timestamp9_18-1.4.0-7PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 timestamp9_18 timestamp9_18-1.4.0-7PGDG.rhel9.8.aarch64.rpm pgdg 1.4.0 17.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/timestamp9_18-1.4.0-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 timestamp9_18 timestamp9_18-1.4.0-7PGDG.rhel9.7.aarch64.rpm pgdg 1.4.0 17.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/timestamp9_18-1.4.0-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 timestamp9_18 timestamp9_18-1.4.0-4PGDG.rhel9.8.aarch64.rpm pgdg 1.4.0 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/timestamp9_18-1.4.0-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 timestamp9_18 timestamp9_18-1.4.0-3PGDG.rhel9.aarch64.rpm pgdg 1.4.0 17.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/timestamp9_18-1.4.0-3PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 timestamp9_18 timestamp9_18-1.4.0-7PGDG.rhel10.3.x86_64.rpm pgdg 1.4.0 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/timestamp9_18-1.4.0-7PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 timestamp9_18 timestamp9_18-1.4.0-7PGDG.rhel10.2.x86_64.rpm pgdg 1.4.0 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/timestamp9_18-1.4.0-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 timestamp9_18 timestamp9_18-1.4.0-7PGDG.rhel10.1.x86_64.rpm pgdg 1.4.0 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/timestamp9_18-1.4.0-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 timestamp9_18 timestamp9_18-1.4.0-4PGDG.rhel10.2.x86_64.rpm pgdg 1.4.0 17.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/timestamp9_18-1.4.0-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 timestamp9_18 timestamp9_18-1.4.0-3PGDG.rhel10.x86_64.rpm pgdg 1.4.0 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/timestamp9_18-1.4.0-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 timestamp9_18 timestamp9_18-1.4.0-7PGDG.rhel10.2.aarch64.rpm pgdg 1.4.0 18.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/timestamp9_18-1.4.0-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 timestamp9_18 timestamp9_18-1.4.0-7PGDG.rhel10.1.aarch64.rpm pgdg 1.4.0 18.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/timestamp9_18-1.4.0-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 timestamp9_18 timestamp9_18-1.4.0-4PGDG.rhel10.2.aarch64.rpm pgdg 1.4.0 17.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/timestamp9_18-1.4.0-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 timestamp9_18 timestamp9_18-1.4.0-3PGDG.rhel10.aarch64.rpm pgdg 1.4.0 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/timestamp9_18-1.4.0-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-3.pgdg12+1_amd64.deb pgdg 1.4.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-3.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg12+2_amd64.deb pgdg 1.4.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg12+1_amd64.deb pgdg 1.4.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-3.pgdg12+1_arm64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-3.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg12+2_arm64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg12+1_arm64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-3.pgdg13+1_amd64.deb pgdg 1.4.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-3.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg13+2_amd64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg13+1_amd64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-3.pgdg13+1_arm64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-3.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg13+2_arm64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg13+1_arm64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-3.pgdg22.04+1_amd64.deb pgdg 1.4.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg22.04+2_amd64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg22.04+1_amd64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-3.pgdg22.04+1_arm64.deb pgdg 1.4.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg22.04+2_arm64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg22.04+1_arm64.deb pgdg 1.4.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-3.pgdg24.04+1_amd64.deb pgdg 1.4.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg24.04+2_amd64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg24.04+1_amd64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-3.pgdg24.04+1_arm64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg24.04+2_arm64.deb pgdg 1.4.0 10.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg24.04+1_arm64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-3.pgdg26.04+1_amd64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg26.04+2_amd64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg26.04+1_amd64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-3.pgdg26.04+1_arm64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg26.04+2_arm64.deb pgdg 1.4.0 10.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg26.04+1_arm64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 timestamp9_17 timestamp9_17-1.4.0-7PGDG.rhel8.10.x86_64.rpm pgdg 1.4.0 18.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/timestamp9_17-1.4.0-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 timestamp9_17 timestamp9_17-1.4.0-2PGDG.rhel8.x86_64.rpm pgdg 1.4.0 17.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/timestamp9_17-1.4.0-2PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 timestamp9_17 timestamp9_17-1.4.0-7PGDG.rhel8.10.aarch64.rpm pgdg 1.4.0 17.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/timestamp9_17-1.4.0-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 timestamp9_17 timestamp9_17-1.4.0-2PGDG.rhel8.aarch64.rpm pgdg 1.4.0 17.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/timestamp9_17-1.4.0-2PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 timestamp9_17 timestamp9_17-1.4.0-7PGDG.rhel9.9.x86_64.rpm pgdg 1.4.0 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/timestamp9_17-1.4.0-7PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 timestamp9_17 timestamp9_17-1.4.0-7PGDG.rhel9.8.x86_64.rpm pgdg 1.4.0 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/timestamp9_17-1.4.0-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 timestamp9_17 timestamp9_17-1.4.0-7PGDG.rhel9.7.x86_64.rpm pgdg 1.4.0 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/timestamp9_17-1.4.0-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 timestamp9_17 timestamp9_17-1.4.0-4PGDG.rhel9.8.x86_64.rpm pgdg 1.4.0 17.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/timestamp9_17-1.4.0-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 timestamp9_17 timestamp9_17-1.4.0-2PGDG.rhel9.x86_64.rpm pgdg 1.4.0 17.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/timestamp9_17-1.4.0-2PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 timestamp9_17 timestamp9_17-1.4.0-7PGDG.rhel9.9.aarch64.rpm pgdg 1.4.0 17.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/timestamp9_17-1.4.0-7PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 timestamp9_17 timestamp9_17-1.4.0-7PGDG.rhel9.8.aarch64.rpm pgdg 1.4.0 17.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/timestamp9_17-1.4.0-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 timestamp9_17 timestamp9_17-1.4.0-7PGDG.rhel9.7.aarch64.rpm pgdg 1.4.0 17.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/timestamp9_17-1.4.0-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 timestamp9_17 timestamp9_17-1.4.0-4PGDG.rhel9.8.aarch64.rpm pgdg 1.4.0 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/timestamp9_17-1.4.0-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 timestamp9_17 timestamp9_17-1.4.0-2PGDG.rhel9.aarch64.rpm pgdg 1.4.0 17.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/timestamp9_17-1.4.0-2PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 timestamp9_17 timestamp9_17-1.4.0-7PGDG.rhel10.3.x86_64.rpm pgdg 1.4.0 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/timestamp9_17-1.4.0-7PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 timestamp9_17 timestamp9_17-1.4.0-7PGDG.rhel10.2.x86_64.rpm pgdg 1.4.0 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/timestamp9_17-1.4.0-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 timestamp9_17 timestamp9_17-1.4.0-7PGDG.rhel10.1.x86_64.rpm pgdg 1.4.0 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/timestamp9_17-1.4.0-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 timestamp9_17 timestamp9_17-1.4.0-4PGDG.rhel10.2.x86_64.rpm pgdg 1.4.0 17.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/timestamp9_17-1.4.0-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 timestamp9_17 timestamp9_17-1.4.0-3PGDG.rhel10.x86_64.rpm pgdg 1.4.0 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/timestamp9_17-1.4.0-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 timestamp9_17 timestamp9_17-1.4.0-7PGDG.rhel10.2.aarch64.rpm pgdg 1.4.0 18.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/timestamp9_17-1.4.0-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 timestamp9_17 timestamp9_17-1.4.0-7PGDG.rhel10.1.aarch64.rpm pgdg 1.4.0 18.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/timestamp9_17-1.4.0-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 timestamp9_17 timestamp9_17-1.4.0-4PGDG.rhel10.2.aarch64.rpm pgdg 1.4.0 17.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/timestamp9_17-1.4.0-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 timestamp9_17 timestamp9_17-1.4.0-3PGDG.rhel10.aarch64.rpm pgdg 1.4.0 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/timestamp9_17-1.4.0-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-3.pgdg12+1_amd64.deb pgdg 1.4.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-3.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg12+2_amd64.deb pgdg 1.4.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg12+1_amd64.deb pgdg 1.4.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-3.pgdg12+1_arm64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-3.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg12+2_arm64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg12+1_arm64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-3.pgdg13+1_amd64.deb pgdg 1.4.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-3.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg13+2_amd64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg13+1_amd64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-3.pgdg13+1_arm64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-3.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg13+2_arm64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg13+1_arm64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-3.pgdg22.04+1_amd64.deb pgdg 1.4.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg22.04+2_amd64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg22.04+1_amd64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-3.pgdg22.04+1_arm64.deb pgdg 1.4.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg22.04+2_arm64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg22.04+1_arm64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-3.pgdg24.04+1_amd64.deb pgdg 1.4.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg24.04+2_amd64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg24.04+1_amd64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-3.pgdg24.04+1_arm64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg24.04+2_arm64.deb pgdg 1.4.0 10.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg24.04+1_arm64.deb pgdg 1.4.0 10.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-3.pgdg26.04+1_amd64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg26.04+2_amd64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg26.04+1_amd64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-3.pgdg26.04+1_arm64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg26.04+2_arm64.deb pgdg 1.4.0 10.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg26.04+1_arm64.deb pgdg 1.4.0 10.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 timestamp9_16 timestamp9_16-1.4.0-7PGDG.rhel8.10.x86_64.rpm pgdg 1.4.0 18.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/timestamp9_16-1.4.0-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 timestamp9_16 timestamp9_16-1.4.0-2PGDG.rhel8.x86_64.rpm pgdg 1.4.0 17.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/timestamp9_16-1.4.0-2PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 timestamp9_16 timestamp9_16-1.4.0-7PGDG.rhel8.10.aarch64.rpm pgdg 1.4.0 17.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/timestamp9_16-1.4.0-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 timestamp9_16 timestamp9_16-1.4.0-2PGDG.rhel8.aarch64.rpm pgdg 1.4.0 17.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/timestamp9_16-1.4.0-2PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 timestamp9_16 timestamp9_16-1.4.0-7PGDG.rhel9.9.x86_64.rpm pgdg 1.4.0 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/timestamp9_16-1.4.0-7PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 timestamp9_16 timestamp9_16-1.4.0-7PGDG.rhel9.8.x86_64.rpm pgdg 1.4.0 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/timestamp9_16-1.4.0-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 timestamp9_16 timestamp9_16-1.4.0-7PGDG.rhel9.7.x86_64.rpm pgdg 1.4.0 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/timestamp9_16-1.4.0-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 timestamp9_16 timestamp9_16-1.4.0-4PGDG.rhel9.8.x86_64.rpm pgdg 1.4.0 17.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/timestamp9_16-1.4.0-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 timestamp9_16 timestamp9_16-1.4.0-2PGDG.rhel9.x86_64.rpm pgdg 1.4.0 17.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/timestamp9_16-1.4.0-2PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 timestamp9_16 timestamp9_16-1.4.0-7PGDG.rhel9.9.aarch64.rpm pgdg 1.4.0 17.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/timestamp9_16-1.4.0-7PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 timestamp9_16 timestamp9_16-1.4.0-7PGDG.rhel9.8.aarch64.rpm pgdg 1.4.0 17.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/timestamp9_16-1.4.0-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 timestamp9_16 timestamp9_16-1.4.0-7PGDG.rhel9.7.aarch64.rpm pgdg 1.4.0 17.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/timestamp9_16-1.4.0-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 timestamp9_16 timestamp9_16-1.4.0-4PGDG.rhel9.8.aarch64.rpm pgdg 1.4.0 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/timestamp9_16-1.4.0-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 timestamp9_16 timestamp9_16-1.4.0-2PGDG.rhel9.aarch64.rpm pgdg 1.4.0 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/timestamp9_16-1.4.0-2PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 timestamp9_16 timestamp9_16-1.4.0-7PGDG.rhel10.3.x86_64.rpm pgdg 1.4.0 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/timestamp9_16-1.4.0-7PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 timestamp9_16 timestamp9_16-1.4.0-7PGDG.rhel10.2.x86_64.rpm pgdg 1.4.0 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/timestamp9_16-1.4.0-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 timestamp9_16 timestamp9_16-1.4.0-7PGDG.rhel10.1.x86_64.rpm pgdg 1.4.0 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/timestamp9_16-1.4.0-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 timestamp9_16 timestamp9_16-1.4.0-4PGDG.rhel10.2.x86_64.rpm pgdg 1.4.0 17.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/timestamp9_16-1.4.0-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 timestamp9_16 timestamp9_16-1.4.0-3PGDG.rhel10.x86_64.rpm pgdg 1.4.0 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/timestamp9_16-1.4.0-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 timestamp9_16 timestamp9_16-1.4.0-7PGDG.rhel10.2.aarch64.rpm pgdg 1.4.0 18.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/timestamp9_16-1.4.0-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 timestamp9_16 timestamp9_16-1.4.0-7PGDG.rhel10.1.aarch64.rpm pgdg 1.4.0 18.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/timestamp9_16-1.4.0-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 timestamp9_16 timestamp9_16-1.4.0-4PGDG.rhel10.2.aarch64.rpm pgdg 1.4.0 17.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/timestamp9_16-1.4.0-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 timestamp9_16 timestamp9_16-1.4.0-3PGDG.rhel10.aarch64.rpm pgdg 1.4.0 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/timestamp9_16-1.4.0-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-3.pgdg12+1_amd64.deb pgdg 1.4.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-3.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg12+2_amd64.deb pgdg 1.4.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg12+1_amd64.deb pgdg 1.4.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-3.pgdg12+1_arm64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-3.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg12+2_arm64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg12+1_arm64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-3.pgdg13+1_amd64.deb pgdg 1.4.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-3.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg13+2_amd64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg13+1_amd64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-3.pgdg13+1_arm64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-3.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg13+2_arm64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg13+1_arm64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-3.pgdg22.04+1_amd64.deb pgdg 1.4.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg22.04+2_amd64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg22.04+1_amd64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-3.pgdg22.04+1_arm64.deb pgdg 1.4.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg22.04+2_arm64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg22.04+1_arm64.deb pgdg 1.4.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-3.pgdg24.04+1_amd64.deb pgdg 1.4.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg24.04+2_amd64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg24.04+1_amd64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-3.pgdg24.04+1_arm64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg24.04+2_arm64.deb pgdg 1.4.0 10.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg24.04+1_arm64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-3.pgdg26.04+1_amd64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg26.04+2_amd64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg26.04+1_amd64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-3.pgdg26.04+1_arm64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg26.04+2_arm64.deb pgdg 1.4.0 10.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg26.04+1_arm64.deb pgdg 1.4.0 10.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 timestamp9_15 timestamp9_15-1.4.0-7PGDG.rhel8.10.x86_64.rpm pgdg 1.4.0 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/timestamp9_15-1.4.0-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 timestamp9_15 timestamp9_15-1.3.0-1.rhel8.x86_64.rpm pgdg 1.3.0 17.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/timestamp9_15-1.3.0-1.rhel8.x86_64.rpm
@ el8.x86_64 15 timestamp9_15 timestamp9_15-1.1.0-1.rhel8.x86_64.rpm pgdg 1.1.0 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/timestamp9_15-1.1.0-1.rhel8.x86_64.rpm
@ el8.aarch64 15 timestamp9_15 timestamp9_15-1.4.0-7PGDG.rhel8.10.aarch64.rpm pgdg 1.4.0 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/timestamp9_15-1.4.0-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 timestamp9_15 timestamp9_15-1.3.0-1.rhel8.aarch64.rpm pgdg 1.3.0 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/timestamp9_15-1.3.0-1.rhel8.aarch64.rpm
@ el8.aarch64 15 timestamp9_15 timestamp9_15-1.1.0-1.rhel8.aarch64.rpm pgdg 1.1.0 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/timestamp9_15-1.1.0-1.rhel8.aarch64.rpm
@ el9.x86_64 15 timestamp9_15 timestamp9_15-1.4.0-7PGDG.rhel9.9.x86_64.rpm pgdg 1.4.0 18.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/timestamp9_15-1.4.0-7PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 timestamp9_15 timestamp9_15-1.4.0-7PGDG.rhel9.8.x86_64.rpm pgdg 1.4.0 18.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/timestamp9_15-1.4.0-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 timestamp9_15 timestamp9_15-1.4.0-7PGDG.rhel9.7.x86_64.rpm pgdg 1.4.0 18.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/timestamp9_15-1.4.0-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 timestamp9_15 timestamp9_15-1.4.0-4PGDG.rhel9.8.x86_64.rpm pgdg 1.4.0 17.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/timestamp9_15-1.4.0-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 timestamp9_15 timestamp9_15-1.3.0-1.rhel9.x86_64.rpm pgdg 1.3.0 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/timestamp9_15-1.3.0-1.rhel9.x86_64.rpm
@ el9.x86_64 15 timestamp9_15 timestamp9_15-1.1.0-1.rhel9.x86_64.rpm pgdg 1.1.0 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/timestamp9_15-1.1.0-1.rhel9.x86_64.rpm
@ el9.aarch64 15 timestamp9_15 timestamp9_15-1.4.0-7PGDG.rhel9.9.aarch64.rpm pgdg 1.4.0 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/timestamp9_15-1.4.0-7PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 timestamp9_15 timestamp9_15-1.4.0-7PGDG.rhel9.8.aarch64.rpm pgdg 1.4.0 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/timestamp9_15-1.4.0-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 timestamp9_15 timestamp9_15-1.4.0-7PGDG.rhel9.7.aarch64.rpm pgdg 1.4.0 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/timestamp9_15-1.4.0-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 timestamp9_15 timestamp9_15-1.4.0-4PGDG.rhel9.8.aarch64.rpm pgdg 1.4.0 17.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/timestamp9_15-1.4.0-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 timestamp9_15 timestamp9_15-1.3.0-1.rhel9.aarch64.rpm pgdg 1.3.0 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/timestamp9_15-1.3.0-1.rhel9.aarch64.rpm
@ el9.aarch64 15 timestamp9_15 timestamp9_15-1.1.0-1.rhel9.aarch64.rpm pgdg 1.1.0 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/timestamp9_15-1.1.0-1.rhel9.aarch64.rpm
@ el10.x86_64 15 timestamp9_15 timestamp9_15-1.4.0-7PGDG.rhel10.3.x86_64.rpm pgdg 1.4.0 18.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/timestamp9_15-1.4.0-7PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 timestamp9_15 timestamp9_15-1.4.0-7PGDG.rhel10.2.x86_64.rpm pgdg 1.4.0 18.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/timestamp9_15-1.4.0-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 timestamp9_15 timestamp9_15-1.4.0-7PGDG.rhel10.1.x86_64.rpm pgdg 1.4.0 18.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/timestamp9_15-1.4.0-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 timestamp9_15 timestamp9_15-1.4.0-4PGDG.rhel10.2.x86_64.rpm pgdg 1.4.0 17.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/timestamp9_15-1.4.0-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 timestamp9_15 timestamp9_15-1.4.0-3PGDG.rhel10.x86_64.rpm pgdg 1.4.0 18.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/timestamp9_15-1.4.0-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 timestamp9_15 timestamp9_15-1.4.0-7PGDG.rhel10.2.aarch64.rpm pgdg 1.4.0 18.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/timestamp9_15-1.4.0-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 timestamp9_15 timestamp9_15-1.4.0-7PGDG.rhel10.1.aarch64.rpm pgdg 1.4.0 18.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/timestamp9_15-1.4.0-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 timestamp9_15 timestamp9_15-1.4.0-4PGDG.rhel10.2.aarch64.rpm pgdg 1.4.0 17.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/timestamp9_15-1.4.0-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 timestamp9_15 timestamp9_15-1.4.0-3PGDG.rhel10.aarch64.rpm pgdg 1.4.0 18.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/timestamp9_15-1.4.0-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-3.pgdg12+1_amd64.deb pgdg 1.4.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-3.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg12+2_amd64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg12+1_amd64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-3.pgdg12+1_arm64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-3.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg12+2_arm64.deb pgdg 1.4.0 10.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg12+1_arm64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-3.pgdg13+1_amd64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-3.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg13+2_amd64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg13+1_amd64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-3.pgdg13+1_arm64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-3.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg13+2_arm64.deb pgdg 1.4.0 10.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg13+1_arm64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-3.pgdg22.04+1_amd64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg22.04+2_amd64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg22.04+1_amd64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-3.pgdg22.04+1_arm64.deb pgdg 1.4.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg22.04+2_arm64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg22.04+1_arm64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-3.pgdg24.04+1_amd64.deb pgdg 1.4.0 9.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg24.04+2_amd64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg24.04+1_amd64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-3.pgdg24.04+1_arm64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg24.04+2_arm64.deb pgdg 1.4.0 10.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg24.04+1_arm64.deb pgdg 1.4.0 10.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-3.pgdg26.04+1_amd64.deb pgdg 1.4.0 10.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg26.04+2_amd64.deb pgdg 1.4.0 10.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg26.04+1_amd64.deb pgdg 1.4.0 10.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-3.pgdg26.04+1_arm64.deb pgdg 1.4.0 10.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg26.04+2_arm64.deb pgdg 1.4.0 10.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg26.04+1_arm64.deb pgdg 1.4.0 10.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `timestamp9` 扩展的 RPM / DEB 包：

```bash
pig build pkg timestamp9         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `timestamp9` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 仓库已经添加并启用：

```bash
pig repo add pgdg -u          # 添加 PGDG 仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install timestamp9
```

```bash {tab="pig" value="pig"}
pig ext install -y timestamp9 -v 19  # PG 19
pig ext install -y timestamp9 -v 18  # PG 18
pig ext install -y timestamp9 -v 17  # PG 17
pig ext install -y timestamp9 -v 16  # PG 16
pig ext install -y timestamp9 -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y timestamp9_19       # PG 19
dnf install -y timestamp9_18       # PG 18
dnf install -y timestamp9_17       # PG 17
dnf install -y timestamp9_16       # PG 16
dnf install -y timestamp9_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-timestamp9   # PG 19
apt install -y postgresql-18-timestamp9   # PG 18
apt install -y postgresql-17-timestamp9   # PG 17
apt install -y postgresql-16-timestamp9   # PG 16
apt install -y postgresql-15-timestamp9   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "timestamp9";
```




## 用法

> [timestamp9: PostgreSQL 的纳秒精度时间戳类型](https://github.com/optiver/timestamp9)

`timestamp9` 扩展提供纳秒精度的时间戳类型，底层以 64 位整数存储，即自 UNIX 纪元以来的纳秒数。

```sql
CREATE EXTENSION timestamp9;
```

### 数据类型

`timestamp9` 支持从 1970-01-01 到 2262-04-12 的时间戳，精度为纳秒。

### 输入格式

```sql
-- 标准 PostgreSQL 格式
SELECT '2019-09-19 08:30:05'::timestamp9;

-- 带时区的完整纳秒精度
SELECT '2019-09-19 08:30:05.123456789 +0200'::timestamp9;

-- 从 bigint 转换，自纪元以来的纳秒数
SELECT 1568878205123456789::bigint::timestamp9;
```

### 类型转换

- 与 `timestamp` 和 `timestamptz` 之间的相互转换
- 与 `date` 之间的相互转换

转换过程中会保留纳秒精度。

### 运算符

```sql
-- 比较
SELECT '2019-09-19'::timestamp9 > '2019-09-18'::timestamp9;  -- true

-- 与 interval 的算术运算
SELECT '2019-09-19 23:00:00.123456789'::timestamp9 + interval '1 day';

-- 减法
SELECT '2019-09-20'::timestamp9 - '2019-09-19'::timestamp9;
```

### 函数

```sql
SELECT greatest('2019-09-19'::timestamp9, '2019-09-20'::timestamp9);
```

### 索引支持

支持 Btree 和 Hash 索引。
