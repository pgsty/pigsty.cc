---
title: "pg_stat_monitor"
linkTitle: "pg_stat_monitor"
description: "提供查询聚合统计、客户端信息、执行计划详细信息和直方图"
weight: 6240
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/percona/pg_stat_monitor">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">percona/pg_stat_monitor</div>
    <div class="ext-card__desc">https://github.com/percona/pg_stat_monitor</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pg_stat_monitor-2.4.1.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pg_stat_monitor-2.4.1.tar.gz</div>
    <div class="ext-card__desc">pg_stat_monitor-2.4.1.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_stat_monitor`**](/ext/e/pg_stat_monitor) | `2.4.1` | <a class="ext-badge ext-badge--cate stat" href="/ext/cate/stat">STAT</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 6240  | [**`pg_stat_monitor`**](/ext/e/pg_stat_monitor) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`pg_profile`](/ext/e/pg_profile) [`pg_wait_sampling`](/ext/e/pg_wait_sampling) [`pgsentinel`](/ext/e/pgsentinel) [`pg_datasentinel`](/ext/e/pg_datasentinel) [`powa`](/ext/e/powa) [`pg_stat_statements`](/ext/e/pg_stat_statements) [`pg_store_plans`](/ext/e/pg_store_plans) [`pg_stat_plans`](/ext/e/pg_stat_plans) [`pg_track_settings`](/ext/e/pg_track_settings) [`pg_track_optimizer`](/ext/e/pg_track_optimizer) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#stat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.4.1` | {{< pgvers "19,18,17,16,15" >}} | `pg_stat_monitor` | - |
| [**RPM**](/ext/rpm#stat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.4.1` | {{< pgvers "19,18,17,16,15" >}} | `pg_stat_monitor_$v` | - |
| [**DEB**](/ext/deb#stat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.4.1` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-stat-monitor` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 2.4.1 6 | AVAIL PGDG 2.4.1 9 | AVAIL PGDG 2.4.1 11 | AVAIL PGDG 2.4.1 12 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 2.4.1 6 | AVAIL PGDG 2.4.1 9 | AVAIL PGDG 2.4.1 11 | AVAIL PGDG 2.4.1 12 |
| el9.x86_64 | AVAIL PGDG 2.4.1 3 | AVAIL PGDG 2.4.1 14 | AVAIL PGDG 2.4.1 17 | AVAIL PGDG 2.4.1 19 | AVAIL PGDG 2.4.1 20 |
| el9.aarch64 | AVAIL PGDG 2.4.1 3 | AVAIL PGDG 2.4.1 14 | AVAIL PGDG 2.4.1 17 | AVAIL PGDG 2.4.1 19 | AVAIL PGDG 2.4.1 20 |
| el10.x86_64 | AVAIL PGDG 2.4.1 3 | AVAIL PGDG 2.4.1 14 | AVAIL PGDG 2.4.1 16 | AVAIL PGDG 2.4.1 16 | AVAIL PGDG 2.4.1 16 |
| el10.aarch64 | AVAIL PGDG 2.4.1 3 | AVAIL PGDG 2.4.1 14 | AVAIL PGDG 2.4.1 16 | AVAIL PGDG 2.4.1 16 | AVAIL PGDG 2.4.1 16 |
| d12.x86_64 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 |
| d12.aarch64 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 |
| d13.x86_64 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 |
| d13.aarch64 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 |
| u22.x86_64 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 |
| u22.aarch64 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 |
| u24.x86_64 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 |
| u24.aarch64 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 |
| u26.x86_64 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 |
| u26.aarch64 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 | AVAIL PIGSTY 2.4.1 1 |
@ el9.x86_64 19 pg_stat_monitor_19 pg_stat_monitor_19-2.4.1-1PGDG.rhel9.9.x86_64.rpm pgdg 2.4.1 43.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_stat_monitor_19-2.4.1-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pg_stat_monitor_19 pg_stat_monitor_19-2.4.1-1PGDG.rhel9.8.x86_64.rpm pgdg 2.4.1 43.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_stat_monitor_19-2.4.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pg_stat_monitor_19 pg_stat_monitor_19-2.4.1-1PGDG.rhel9.7.x86_64.rpm pgdg 2.4.1 43.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_stat_monitor_19-2.4.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 pg_stat_monitor_19 pg_stat_monitor_19-2.4.1-1PGDG.rhel9.9.aarch64.rpm pgdg 2.4.1 42.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_stat_monitor_19-2.4.1-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pg_stat_monitor_19 pg_stat_monitor_19-2.4.1-1PGDG.rhel9.8.aarch64.rpm pgdg 2.4.1 42.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_stat_monitor_19-2.4.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pg_stat_monitor_19 pg_stat_monitor_19-2.4.1-1PGDG.rhel9.7.aarch64.rpm pgdg 2.4.1 42.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_stat_monitor_19-2.4.1-1PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 pg_stat_monitor_19 pg_stat_monitor_19-2.4.1-1PGDG.rhel10.3.x86_64.rpm pgdg 2.4.1 43.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_stat_monitor_19-2.4.1-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pg_stat_monitor_19 pg_stat_monitor_19-2.4.1-1PGDG.rhel10.2.x86_64.rpm pgdg 2.4.1 43.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_stat_monitor_19-2.4.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pg_stat_monitor_19 pg_stat_monitor_19-2.4.1-1PGDG.rhel10.1.x86_64.rpm pgdg 2.4.1 43.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_stat_monitor_19-2.4.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 pg_stat_monitor_19 pg_stat_monitor_19-2.4.1-1PGDG.rhel10.3.aarch64.rpm pgdg 2.4.1 42.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_stat_monitor_19-2.4.1-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pg_stat_monitor_19 pg_stat_monitor_19-2.4.1-1PGDG.rhel10.2.aarch64.rpm pgdg 2.4.1 42.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_stat_monitor_19-2.4.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pg_stat_monitor_19 pg_stat_monitor_19-2.4.1-1PGDG.rhel10.1.aarch64.rpm pgdg 2.4.1 42.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_stat_monitor_19-2.4.1-1PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-stat-monitor postgresql-19-pg-stat-monitor_2.4.1-1PGSTY~bookworm_amd64.deb pigsty 2.4.1 73.9KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-stat-monitor/postgresql-19-pg-stat-monitor_2.4.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-stat-monitor postgresql-19-pg-stat-monitor_2.4.1-1PGSTY~bookworm_arm64.deb pigsty 2.4.1 71.0KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-stat-monitor/postgresql-19-pg-stat-monitor_2.4.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-stat-monitor postgresql-19-pg-stat-monitor_2.4.1-1PGSTY~trixie_amd64.deb pigsty 2.4.1 74.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-stat-monitor/postgresql-19-pg-stat-monitor_2.4.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-stat-monitor postgresql-19-pg-stat-monitor_2.4.1-1PGSTY~trixie_arm64.deb pigsty 2.4.1 71.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-stat-monitor/postgresql-19-pg-stat-monitor_2.4.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-stat-monitor postgresql-19-pg-stat-monitor_2.4.1-1PGSTY~jammy_amd64.deb pigsty 2.4.1 78.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-stat-monitor/postgresql-19-pg-stat-monitor_2.4.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-stat-monitor postgresql-19-pg-stat-monitor_2.4.1-1PGSTY~jammy_arm64.deb pigsty 2.4.1 75.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-stat-monitor/postgresql-19-pg-stat-monitor_2.4.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-stat-monitor postgresql-19-pg-stat-monitor_2.4.1-1PGSTY~noble_amd64.deb pigsty 2.4.1 75.1KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-stat-monitor/postgresql-19-pg-stat-monitor_2.4.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-stat-monitor postgresql-19-pg-stat-monitor_2.4.1-1PGSTY~noble_arm64.deb pigsty 2.4.1 73.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-stat-monitor/postgresql-19-pg-stat-monitor_2.4.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-stat-monitor postgresql-19-pg-stat-monitor_2.4.1-1PGSTY~resolute_amd64.deb pigsty 2.4.1 74.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-stat-monitor/postgresql-19-pg-stat-monitor_2.4.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-stat-monitor postgresql-19-pg-stat-monitor_2.4.1-1PGSTY~resolute_arm64.deb pigsty 2.4.1 72.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-stat-monitor/postgresql-19-pg-stat-monitor_2.4.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.1-1PGDG.rhel8.10.x86_64.rpm pgdg 2.4.1 43.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_stat_monitor_18-2.4.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.0-4PGDG.rhel8.10.x86_64.rpm pgdg 2.4.0 43.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_stat_monitor_18-2.4.0-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.0-1PGSTY.el8.x86_64.rpm pigsty 2.4.0 82.2KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_stat_monitor_18-2.4.0-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.4.0 43.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_stat_monitor_18-2.4.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.3.2-1PGDG.rhel8.10.x86_64.rpm pgdg 2.3.2 43.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_stat_monitor_18-2.3.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.3.1-1PGDG.rhel8.10.x86_64.rpm pgdg 2.3.1 43.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_stat_monitor_18-2.3.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.1-1PGDG.rhel8.10.aarch64.rpm pgdg 2.4.1 43.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_stat_monitor_18-2.4.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.0-4PGDG.rhel8.10.aarch64.rpm pgdg 2.4.0 43.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_stat_monitor_18-2.4.0-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.0-1PGSTY.el8.aarch64.rpm pigsty 2.4.0 80.9KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_stat_monitor_18-2.4.0-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.4.0 42.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_stat_monitor_18-2.4.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.3.2-1PGDG.rhel8.10.aarch64.rpm pgdg 2.3.2 42.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_stat_monitor_18-2.3.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.3.1-1PGDG.rhel8.10.aarch64.rpm pgdg 2.3.1 42.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_stat_monitor_18-2.3.1-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.1-1PGDG.rhel9.9.x86_64.rpm pgdg 2.4.1 42.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_stat_monitor_18-2.4.1-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.1-1PGDG.rhel9.8.x86_64.rpm pgdg 2.4.1 42.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_stat_monitor_18-2.4.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.1-1PGDG.rhel9.7.x86_64.rpm pgdg 2.4.1 42.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_stat_monitor_18-2.4.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.0-4PGDG.rhel9.9.x86_64.rpm pgdg 2.4.0 42.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_stat_monitor_18-2.4.0-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.0-4PGDG.rhel9.8.x86_64.rpm pgdg 2.4.0 42.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_stat_monitor_18-2.4.0-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.0-4PGDG.rhel9.7.x86_64.rpm pgdg 2.4.0 42.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_stat_monitor_18-2.4.0-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.0-1PGSTY.el9.x86_64.rpm pigsty 2.4.0 83.5KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_stat_monitor_18-2.4.0-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.4.0 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_stat_monitor_18-2.4.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.4.0 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_stat_monitor_18-2.4.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.3.2-1PGDG.rhel9.8.x86_64.rpm pgdg 2.3.2 42.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_stat_monitor_18-2.3.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.3.2-1PGDG.rhel9.7.x86_64.rpm pgdg 2.3.2 42.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_stat_monitor_18-2.3.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.3.2-1PGDG.rhel9.6.x86_64.rpm pgdg 2.3.2 42.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_stat_monitor_18-2.3.2-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.3.1-1PGDG.rhel9.7.x86_64.rpm pgdg 2.3.1 42.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_stat_monitor_18-2.3.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.3.1-1PGDG.rhel9.6.x86_64.rpm pgdg 2.3.1 42.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_stat_monitor_18-2.3.1-1PGDG.rhel9.6.x86_64.rpm
@ el9.aarch64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.1-1PGDG.rhel9.9.aarch64.rpm pgdg 2.4.1 42.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_stat_monitor_18-2.4.1-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.1-1PGDG.rhel9.8.aarch64.rpm pgdg 2.4.1 42.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_stat_monitor_18-2.4.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.1-1PGDG.rhel9.7.aarch64.rpm pgdg 2.4.1 42.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_stat_monitor_18-2.4.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.0-4PGDG.rhel9.9.aarch64.rpm pgdg 2.4.0 42.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_stat_monitor_18-2.4.0-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.0-4PGDG.rhel9.8.aarch64.rpm pgdg 2.4.0 42.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_stat_monitor_18-2.4.0-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.0-4PGDG.rhel9.7.aarch64.rpm pgdg 2.4.0 42.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_stat_monitor_18-2.4.0-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.0-1PGSTY.el9.aarch64.rpm pigsty 2.4.0 82.4KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_stat_monitor_18-2.4.0-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.4.0 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_stat_monitor_18-2.4.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.4.0 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_stat_monitor_18-2.4.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.3.2-1PGDG.rhel9.8.aarch64.rpm pgdg 2.3.2 41.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_stat_monitor_18-2.3.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.3.2-1PGDG.rhel9.7.aarch64.rpm pgdg 2.3.2 41.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_stat_monitor_18-2.3.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.3.2-1PGDG.rhel9.6.aarch64.rpm pgdg 2.3.2 42.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_stat_monitor_18-2.3.2-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.3.1-1PGDG.rhel9.7.aarch64.rpm pgdg 2.3.1 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_stat_monitor_18-2.3.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.3.1-1PGDG.rhel9.6.aarch64.rpm pgdg 2.3.1 41.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_stat_monitor_18-2.3.1-1PGDG.rhel9.6.aarch64.rpm
@ el10.x86_64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.1-1PGDG.rhel10.3.x86_64.rpm pgdg 2.4.1 43.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_stat_monitor_18-2.4.1-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.1-1PGDG.rhel10.2.x86_64.rpm pgdg 2.4.1 43.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_stat_monitor_18-2.4.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.1-1PGDG.rhel10.1.x86_64.rpm pgdg 2.4.1 43.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_stat_monitor_18-2.4.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.0-4PGDG.rhel10.3.x86_64.rpm pgdg 2.4.0 42.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_stat_monitor_18-2.4.0-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.0-4PGDG.rhel10.2.x86_64.rpm pgdg 2.4.0 42.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_stat_monitor_18-2.4.0-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.0-4PGDG.rhel10.1.x86_64.rpm pgdg 2.4.0 42.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_stat_monitor_18-2.4.0-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.0-1PGSTY.el10.x86_64.rpm pigsty 2.4.0 83.9KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_stat_monitor_18-2.4.0-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.4.0 42.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_stat_monitor_18-2.4.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.4.0 42.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_stat_monitor_18-2.4.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.3.2-1PGDG.rhel10.2.x86_64.rpm pgdg 2.3.2 42.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_stat_monitor_18-2.3.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.3.2-1PGDG.rhel10.1.x86_64.rpm pgdg 2.3.2 42.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_stat_monitor_18-2.3.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.3.2-1PGDG.rhel10.0.x86_64.rpm pgdg 2.3.2 43.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_stat_monitor_18-2.3.2-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.3.1-1PGDGrhel10.1.x86_64.rpm pgdg 2.3.1 42.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_stat_monitor_18-2.3.1-1PGDGrhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.3.1-1PGDGrhel10.0.x86_64.rpm pgdg 2.3.1 42.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_stat_monitor_18-2.3.1-1PGDGrhel10.0.x86_64.rpm
@ el10.aarch64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.1-1PGDG.rhel10.3.aarch64.rpm pgdg 2.4.1 43.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_stat_monitor_18-2.4.1-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.1-1PGDG.rhel10.2.aarch64.rpm pgdg 2.4.1 43.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_stat_monitor_18-2.4.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.1-1PGDG.rhel10.1.aarch64.rpm pgdg 2.4.1 43.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_stat_monitor_18-2.4.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.0-4PGDG.rhel10.3.aarch64.rpm pgdg 2.4.0 43.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_stat_monitor_18-2.4.0-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.0-4PGDG.rhel10.2.aarch64.rpm pgdg 2.4.0 43.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_stat_monitor_18-2.4.0-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.0-4PGDG.rhel10.1.aarch64.rpm pgdg 2.4.0 43.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_stat_monitor_18-2.4.0-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.0-1PGSTY.el10.aarch64.rpm pigsty 2.4.0 83.0KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_stat_monitor_18-2.4.0-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.4.0 42.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_stat_monitor_18-2.4.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.4.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.4.0 42.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_stat_monitor_18-2.4.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.3.2-1PGDG.rhel10.2.aarch64.rpm pgdg 2.3.2 42.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_stat_monitor_18-2.3.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.3.2-1PGDG.rhel10.1.aarch64.rpm pgdg 2.3.2 42.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_stat_monitor_18-2.3.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.3.2-1PGDG.rhel10.0.aarch64.rpm pgdg 2.3.2 42.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_stat_monitor_18-2.3.2-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.3.1-1PGDGrhel10.1.aarch64.rpm pgdg 2.3.1 42.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_stat_monitor_18-2.3.1-1PGDGrhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_stat_monitor_18 pg_stat_monitor_18-2.3.1-1PGDGrhel10.0.aarch64.rpm pgdg 2.3.1 42.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_stat_monitor_18-2.3.1-1PGDGrhel10.0.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-stat-monitor postgresql-18-pg-stat-monitor_2.4.1-1PGSTY~bookworm_amd64.deb pigsty 2.4.1 73.0KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-stat-monitor/postgresql-18-pg-stat-monitor_2.4.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-stat-monitor postgresql-18-pg-stat-monitor_2.4.1-1PGSTY~bookworm_arm64.deb pigsty 2.4.1 71.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-stat-monitor/postgresql-18-pg-stat-monitor_2.4.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-stat-monitor postgresql-18-pg-stat-monitor_2.4.1-1PGSTY~trixie_amd64.deb pigsty 2.4.1 73.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-stat-monitor/postgresql-18-pg-stat-monitor_2.4.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-stat-monitor postgresql-18-pg-stat-monitor_2.4.1-1PGSTY~trixie_arm64.deb pigsty 2.4.1 72.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-stat-monitor/postgresql-18-pg-stat-monitor_2.4.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-stat-monitor postgresql-18-pg-stat-monitor_2.4.1-1PGSTY~jammy_amd64.deb pigsty 2.4.1 77.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-stat-monitor/postgresql-18-pg-stat-monitor_2.4.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-stat-monitor postgresql-18-pg-stat-monitor_2.4.1-1PGSTY~jammy_arm64.deb pigsty 2.4.1 76.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-stat-monitor/postgresql-18-pg-stat-monitor_2.4.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-stat-monitor postgresql-18-pg-stat-monitor_2.4.1-1PGSTY~noble_amd64.deb pigsty 2.4.1 74.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-stat-monitor/postgresql-18-pg-stat-monitor_2.4.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-stat-monitor postgresql-18-pg-stat-monitor_2.4.1-1PGSTY~noble_arm64.deb pigsty 2.4.1 73.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-stat-monitor/postgresql-18-pg-stat-monitor_2.4.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-stat-monitor postgresql-18-pg-stat-monitor_2.4.1-1PGSTY~resolute_amd64.deb pigsty 2.4.1 73.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-stat-monitor/postgresql-18-pg-stat-monitor_2.4.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-stat-monitor postgresql-18-pg-stat-monitor_2.4.1-1PGSTY~resolute_arm64.deb pigsty 2.4.1 73.1KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-stat-monitor/postgresql-18-pg-stat-monitor_2.4.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.1-1PGDG.rhel8.10.x86_64.rpm pgdg 2.4.1 43.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_stat_monitor_17-2.4.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.0-4PGDG.rhel8.10.x86_64.rpm pgdg 2.4.0 43.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_stat_monitor_17-2.4.0-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.0-1PGSTY.el8.x86_64.rpm pigsty 2.4.0 81.7KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_stat_monitor_17-2.4.0-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.4.0 42.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_stat_monitor_17-2.4.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.3.2-1PGDG.rhel8.10.x86_64.rpm pgdg 2.3.2 43.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_stat_monitor_17-2.3.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.3.1-1PGDG.rhel8.10.x86_64.rpm pgdg 2.3.1 43.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_stat_monitor_17-2.3.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.2.0-1PGDG.rhel8.x86_64.rpm pgdg 2.2.0 42.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_stat_monitor_17-2.2.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.1.1-1PGDG.rhel8.x86_64.rpm pgdg 2.1.1 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_stat_monitor_17-2.1.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.1.0-1PGDG.rhel8.x86_64.rpm pgdg 2.1.0 40.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_stat_monitor_17-2.1.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.1-1PGDG.rhel8.10.aarch64.rpm pgdg 2.4.1 43.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_stat_monitor_17-2.4.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.0-4PGDG.rhel8.10.aarch64.rpm pgdg 2.4.0 42.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_stat_monitor_17-2.4.0-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.0-1PGSTY.el8.aarch64.rpm pigsty 2.4.0 80.4KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_stat_monitor_17-2.4.0-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.4.0 42.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_stat_monitor_17-2.4.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.3.2-1PGDG.rhel8.10.aarch64.rpm pgdg 2.3.2 42.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_stat_monitor_17-2.3.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.3.1-1PGDG.rhel8.10.aarch64.rpm pgdg 2.3.1 42.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_stat_monitor_17-2.3.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.2.0-1PGDG.rhel8.aarch64.rpm pgdg 2.2.0 40.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_stat_monitor_17-2.2.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.1.1-1PGDG.rhel8.aarch64.rpm pgdg 2.1.1 40.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_stat_monitor_17-2.1.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.1.0-1PGDG.rhel8.aarch64.rpm pgdg 2.1.0 38.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_stat_monitor_17-2.1.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.1-1PGDG.rhel9.9.x86_64.rpm pgdg 2.4.1 42.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_stat_monitor_17-2.4.1-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.1-1PGDG.rhel9.8.x86_64.rpm pgdg 2.4.1 42.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_stat_monitor_17-2.4.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.1-1PGDG.rhel9.7.x86_64.rpm pgdg 2.4.1 42.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_stat_monitor_17-2.4.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.0-4PGDG.rhel9.9.x86_64.rpm pgdg 2.4.0 42.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_stat_monitor_17-2.4.0-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.0-4PGDG.rhel9.8.x86_64.rpm pgdg 2.4.0 42.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_stat_monitor_17-2.4.0-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.0-4PGDG.rhel9.7.x86_64.rpm pgdg 2.4.0 42.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_stat_monitor_17-2.4.0-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.0-1PGSTY.el9.x86_64.rpm pigsty 2.4.0 82.8KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_stat_monitor_17-2.4.0-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.4.0 41.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_stat_monitor_17-2.4.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.4.0 41.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_stat_monitor_17-2.4.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.3.2-1PGDG.rhel9.8.x86_64.rpm pgdg 2.3.2 42.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_stat_monitor_17-2.3.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.3.2-1PGDG.rhel9.7.x86_64.rpm pgdg 2.3.2 42.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_stat_monitor_17-2.3.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.3.2-1PGDG.rhel9.6.x86_64.rpm pgdg 2.3.2 42.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_stat_monitor_17-2.3.2-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.3.1-1PGDG.rhel9.7.x86_64.rpm pgdg 2.3.1 42.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_stat_monitor_17-2.3.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.3.1-1PGDG.rhel9.6.x86_64.rpm pgdg 2.3.1 42.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_stat_monitor_17-2.3.1-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.2.0-1PGDG.rhel9.x86_64.rpm pgdg 2.2.0 41.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_stat_monitor_17-2.2.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.1.1-1PGDG.rhel9.x86_64.rpm pgdg 2.1.1 40.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_stat_monitor_17-2.1.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.1.0-1PGDG.rhel9.x86_64.rpm pgdg 2.1.0 39.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_stat_monitor_17-2.1.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.1-1PGDG.rhel9.9.aarch64.rpm pgdg 2.4.1 42.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_stat_monitor_17-2.4.1-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.1-1PGDG.rhel9.8.aarch64.rpm pgdg 2.4.1 42.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_stat_monitor_17-2.4.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.1-1PGDG.rhel9.7.aarch64.rpm pgdg 2.4.1 42.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_stat_monitor_17-2.4.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.0-4PGDG.rhel9.9.aarch64.rpm pgdg 2.4.0 42.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_stat_monitor_17-2.4.0-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.0-4PGDG.rhel9.8.aarch64.rpm pgdg 2.4.0 42.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_stat_monitor_17-2.4.0-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.0-4PGDG.rhel9.7.aarch64.rpm pgdg 2.4.0 42.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_stat_monitor_17-2.4.0-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.0-1PGSTY.el9.aarch64.rpm pigsty 2.4.0 81.9KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_stat_monitor_17-2.4.0-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.4.0 41.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_stat_monitor_17-2.4.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.4.0 41.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_stat_monitor_17-2.4.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.3.2-1PGDG.rhel9.8.aarch64.rpm pgdg 2.3.2 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_stat_monitor_17-2.3.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.3.2-1PGDG.rhel9.7.aarch64.rpm pgdg 2.3.2 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_stat_monitor_17-2.3.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.3.2-1PGDG.rhel9.6.aarch64.rpm pgdg 2.3.2 41.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_stat_monitor_17-2.3.2-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.3.1-1PGDG.rhel9.7.aarch64.rpm pgdg 2.3.1 41.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_stat_monitor_17-2.3.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.3.1-1PGDG.rhel9.6.aarch64.rpm pgdg 2.3.1 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_stat_monitor_17-2.3.1-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.2.0-1PGDG.rhel9.aarch64.rpm pgdg 2.2.0 40.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_stat_monitor_17-2.2.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.1.1-1PGDG.rhel9.aarch64.rpm pgdg 2.1.1 39.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_stat_monitor_17-2.1.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.1.0-1PGDG.rhel9.aarch64.rpm pgdg 2.1.0 38.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_stat_monitor_17-2.1.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.1-1PGDG.rhel10.3.x86_64.rpm pgdg 2.4.1 43.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_stat_monitor_17-2.4.1-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.1-1PGDG.rhel10.2.x86_64.rpm pgdg 2.4.1 43.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_stat_monitor_17-2.4.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.1-1PGDG.rhel10.1.x86_64.rpm pgdg 2.4.1 43.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_stat_monitor_17-2.4.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.0-4PGDG.rhel10.3.x86_64.rpm pgdg 2.4.0 42.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_stat_monitor_17-2.4.0-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.0-4PGDG.rhel10.2.x86_64.rpm pgdg 2.4.0 42.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_stat_monitor_17-2.4.0-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.0-4PGDG.rhel10.1.x86_64.rpm pgdg 2.4.0 42.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_stat_monitor_17-2.4.0-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.0-1PGSTY.el10.x86_64.rpm pigsty 2.4.0 83.4KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_stat_monitor_17-2.4.0-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.4.0 42.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_stat_monitor_17-2.4.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.4.0 42.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_stat_monitor_17-2.4.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.3.2-1PGDG.rhel10.2.x86_64.rpm pgdg 2.3.2 42.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_stat_monitor_17-2.3.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.3.2-1PGDG.rhel10.1.x86_64.rpm pgdg 2.3.2 42.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_stat_monitor_17-2.3.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.3.2-1PGDG.rhel10.0.x86_64.rpm pgdg 2.3.2 43.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_stat_monitor_17-2.3.2-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.3.1-1PGDGrhel10.1.x86_64.rpm pgdg 2.3.1 42.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_stat_monitor_17-2.3.1-1PGDGrhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.3.1-1PGDGrhel10.0.x86_64.rpm pgdg 2.3.1 42.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_stat_monitor_17-2.3.1-1PGDGrhel10.0.x86_64.rpm
@ el10.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.2.0-1PGDG.rhel10.x86_64.rpm pgdg 2.2.0 41.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_stat_monitor_17-2.2.0-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.1.1-1PGDG.rhel10.x86_64.rpm pgdg 2.1.1 41.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_stat_monitor_17-2.1.1-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.1-1PGDG.rhel10.3.aarch64.rpm pgdg 2.4.1 43.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_stat_monitor_17-2.4.1-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.1-1PGDG.rhel10.2.aarch64.rpm pgdg 2.4.1 43.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_stat_monitor_17-2.4.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.1-1PGDG.rhel10.1.aarch64.rpm pgdg 2.4.1 43.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_stat_monitor_17-2.4.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.0-4PGDG.rhel10.3.aarch64.rpm pgdg 2.4.0 43.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_stat_monitor_17-2.4.0-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.0-4PGDG.rhel10.2.aarch64.rpm pgdg 2.4.0 43.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_stat_monitor_17-2.4.0-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.0-4PGDG.rhel10.1.aarch64.rpm pgdg 2.4.0 43.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_stat_monitor_17-2.4.0-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.0-1PGSTY.el10.aarch64.rpm pigsty 2.4.0 82.8KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_stat_monitor_17-2.4.0-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.4.0 42.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_stat_monitor_17-2.4.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.4.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.4.0 42.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_stat_monitor_17-2.4.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.3.2-1PGDG.rhel10.2.aarch64.rpm pgdg 2.3.2 42.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_stat_monitor_17-2.3.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.3.2-1PGDG.rhel10.1.aarch64.rpm pgdg 2.3.2 42.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_stat_monitor_17-2.3.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.3.2-1PGDG.rhel10.0.aarch64.rpm pgdg 2.3.2 42.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_stat_monitor_17-2.3.2-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.3.1-1PGDGrhel10.1.aarch64.rpm pgdg 2.3.1 41.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_stat_monitor_17-2.3.1-1PGDGrhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.3.1-1PGDGrhel10.0.aarch64.rpm pgdg 2.3.1 42.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_stat_monitor_17-2.3.1-1PGDGrhel10.0.aarch64.rpm
@ el10.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.2.0-1PGDG.rhel10.aarch64.rpm pgdg 2.2.0 41.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_stat_monitor_17-2.2.0-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 17 pg_stat_monitor_17 pg_stat_monitor_17-2.1.1-1PGDG.rhel10.aarch64.rpm pgdg 2.1.1 40.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_stat_monitor_17-2.1.1-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-stat-monitor postgresql-17-pg-stat-monitor_2.4.1-1PGSTY~bookworm_amd64.deb pigsty 2.4.1 72.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-stat-monitor/postgresql-17-pg-stat-monitor_2.4.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-stat-monitor postgresql-17-pg-stat-monitor_2.4.1-1PGSTY~bookworm_arm64.deb pigsty 2.4.1 70.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-stat-monitor/postgresql-17-pg-stat-monitor_2.4.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-stat-monitor postgresql-17-pg-stat-monitor_2.4.1-1PGSTY~trixie_amd64.deb pigsty 2.4.1 72.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-stat-monitor/postgresql-17-pg-stat-monitor_2.4.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-stat-monitor postgresql-17-pg-stat-monitor_2.4.1-1PGSTY~trixie_arm64.deb pigsty 2.4.1 71.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-stat-monitor/postgresql-17-pg-stat-monitor_2.4.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-stat-monitor postgresql-17-pg-stat-monitor_2.4.1-1PGSTY~jammy_amd64.deb pigsty 2.4.1 82.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-stat-monitor/postgresql-17-pg-stat-monitor_2.4.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-stat-monitor postgresql-17-pg-stat-monitor_2.4.1-1PGSTY~jammy_arm64.deb pigsty 2.4.1 81.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-stat-monitor/postgresql-17-pg-stat-monitor_2.4.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-stat-monitor postgresql-17-pg-stat-monitor_2.4.1-1PGSTY~noble_amd64.deb pigsty 2.4.1 73.6KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-stat-monitor/postgresql-17-pg-stat-monitor_2.4.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-stat-monitor postgresql-17-pg-stat-monitor_2.4.1-1PGSTY~noble_arm64.deb pigsty 2.4.1 73.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-stat-monitor/postgresql-17-pg-stat-monitor_2.4.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-stat-monitor postgresql-17-pg-stat-monitor_2.4.1-1PGSTY~resolute_amd64.deb pigsty 2.4.1 73.1KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-stat-monitor/postgresql-17-pg-stat-monitor_2.4.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-stat-monitor postgresql-17-pg-stat-monitor_2.4.1-1PGSTY~resolute_arm64.deb pigsty 2.4.1 72.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-stat-monitor/postgresql-17-pg-stat-monitor_2.4.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.1-1PGDG.rhel8.10.x86_64.rpm pgdg 2.4.1 43.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_stat_monitor_16-2.4.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.0-4PGDG.rhel8.10.x86_64.rpm pgdg 2.4.0 43.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_stat_monitor_16-2.4.0-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.0-1PGSTY.el8.x86_64.rpm pigsty 2.4.0 81.3KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_stat_monitor_16-2.4.0-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.4.0 42.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_stat_monitor_16-2.4.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.3.2-1PGDG.rhel8.10.x86_64.rpm pgdg 2.3.2 43.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_stat_monitor_16-2.3.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.3.1-1PGDG.rhel8.10.x86_64.rpm pgdg 2.3.1 43.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_stat_monitor_16-2.3.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.2.0-1PGDG.rhel8.x86_64.rpm pgdg 2.2.0 42.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_stat_monitor_16-2.2.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.1.1-1PGDG.rhel8.x86_64.rpm pgdg 2.1.1 41.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_stat_monitor_16-2.1.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.1.0-1PGDG.rhel8.x86_64.rpm pgdg 2.1.0 40.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_stat_monitor_16-2.1.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.0.4-1PGDG.rhel8.x86_64.rpm pgdg 2.0.4 38.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_stat_monitor_16-2.0.4-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.0.2-1PGDG.rhel8.x86_64.rpm pgdg 2.0.2 38.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_stat_monitor_16-2.0.2-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.1-1PGDG.rhel8.10.aarch64.rpm pgdg 2.4.1 42.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_stat_monitor_16-2.4.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.0-4PGDG.rhel8.10.aarch64.rpm pgdg 2.4.0 42.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_stat_monitor_16-2.4.0-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.0-1PGSTY.el8.aarch64.rpm pigsty 2.4.0 80.3KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_stat_monitor_16-2.4.0-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.4.0 42.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_stat_monitor_16-2.4.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.3.2-1PGDG.rhel8.10.aarch64.rpm pgdg 2.3.2 42.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_stat_monitor_16-2.3.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.3.1-1PGDG.rhel8.10.aarch64.rpm pgdg 2.3.1 42.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_stat_monitor_16-2.3.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.2.0-1PGDG.rhel8.aarch64.rpm pgdg 2.2.0 40.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_stat_monitor_16-2.2.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.1.1-1PGDG.rhel8.aarch64.rpm pgdg 2.1.1 40.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_stat_monitor_16-2.1.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.1.0-1PGDG.rhel8.aarch64.rpm pgdg 2.1.0 38.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_stat_monitor_16-2.1.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.0.4-1PGDG.rhel8.aarch64.rpm pgdg 2.0.4 37.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_stat_monitor_16-2.0.4-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.0.2-1PGDG.rhel8.aarch64.rpm pgdg 2.0.2 37.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_stat_monitor_16-2.0.2-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.1-1PGDG.rhel9.9.x86_64.rpm pgdg 2.4.1 42.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_stat_monitor_16-2.4.1-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.1-1PGDG.rhel9.8.x86_64.rpm pgdg 2.4.1 42.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_stat_monitor_16-2.4.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.1-1PGDG.rhel9.7.x86_64.rpm pgdg 2.4.1 42.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_stat_monitor_16-2.4.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.0-4PGDG.rhel9.9.x86_64.rpm pgdg 2.4.0 42.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_stat_monitor_16-2.4.0-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.0-4PGDG.rhel9.8.x86_64.rpm pgdg 2.4.0 42.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_stat_monitor_16-2.4.0-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.0-4PGDG.rhel9.7.x86_64.rpm pgdg 2.4.0 42.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_stat_monitor_16-2.4.0-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.0-1PGSTY.el9.x86_64.rpm pigsty 2.4.0 82.5KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_stat_monitor_16-2.4.0-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.4.0 41.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_stat_monitor_16-2.4.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.4.0 41.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_stat_monitor_16-2.4.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.3.2-1PGDG.rhel9.8.x86_64.rpm pgdg 2.3.2 42.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_stat_monitor_16-2.3.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.3.2-1PGDG.rhel9.7.x86_64.rpm pgdg 2.3.2 42.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_stat_monitor_16-2.3.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.3.2-1PGDG.rhel9.6.x86_64.rpm pgdg 2.3.2 42.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_stat_monitor_16-2.3.2-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.3.1-1PGDG.rhel9.7.x86_64.rpm pgdg 2.3.1 42.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_stat_monitor_16-2.3.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.3.1-1PGDG.rhel9.6.x86_64.rpm pgdg 2.3.1 42.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_stat_monitor_16-2.3.1-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.2.0-1PGDG.rhel9.x86_64.rpm pgdg 2.2.0 41.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_stat_monitor_16-2.2.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.1.1-1PGDG.rhel9.x86_64.rpm pgdg 2.1.1 40.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_stat_monitor_16-2.1.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.1.0-1PGDG.rhel9.x86_64.rpm pgdg 2.1.0 39.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_stat_monitor_16-2.1.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.0.4-1PGDG.rhel9.x86_64.rpm pgdg 2.0.4 38.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_stat_monitor_16-2.0.4-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.0.2-1PGDG.rhel9.x86_64.rpm pgdg 2.0.2 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_stat_monitor_16-2.0.2-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.1-1PGDG.rhel9.9.aarch64.rpm pgdg 2.4.1 42.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_stat_monitor_16-2.4.1-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.1-1PGDG.rhel9.8.aarch64.rpm pgdg 2.4.1 42.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_stat_monitor_16-2.4.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.1-1PGDG.rhel9.7.aarch64.rpm pgdg 2.4.1 42.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_stat_monitor_16-2.4.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.0-4PGDG.rhel9.9.aarch64.rpm pgdg 2.4.0 42.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_stat_monitor_16-2.4.0-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.0-4PGDG.rhel9.8.aarch64.rpm pgdg 2.4.0 42.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_stat_monitor_16-2.4.0-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.0-4PGDG.rhel9.7.aarch64.rpm pgdg 2.4.0 42.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_stat_monitor_16-2.4.0-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.0-1PGSTY.el9.aarch64.rpm pigsty 2.4.0 81.7KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_stat_monitor_16-2.4.0-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.4.0 41.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_stat_monitor_16-2.4.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.4.0 41.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_stat_monitor_16-2.4.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.3.2-1PGDG.rhel9.8.aarch64.rpm pgdg 2.3.2 41.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_stat_monitor_16-2.3.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.3.2-1PGDG.rhel9.7.aarch64.rpm pgdg 2.3.2 41.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_stat_monitor_16-2.3.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.3.2-1PGDG.rhel9.6.aarch64.rpm pgdg 2.3.2 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_stat_monitor_16-2.3.2-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.3.1-1PGDG.rhel9.7.aarch64.rpm pgdg 2.3.1 41.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_stat_monitor_16-2.3.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.3.1-1PGDG.rhel9.6.aarch64.rpm pgdg 2.3.1 41.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_stat_monitor_16-2.3.1-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.2.0-1PGDG.rhel9.aarch64.rpm pgdg 2.2.0 40.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_stat_monitor_16-2.2.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.1.1-1PGDG.rhel9.aarch64.rpm pgdg 2.1.1 39.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_stat_monitor_16-2.1.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.1.0-1PGDG.rhel9.aarch64.rpm pgdg 2.1.0 38.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_stat_monitor_16-2.1.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.0.4-1PGDG.rhel9.aarch64.rpm pgdg 2.0.4 37.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_stat_monitor_16-2.0.4-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.0.2-1PGDG.rhel9.aarch64.rpm pgdg 2.0.2 36.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_stat_monitor_16-2.0.2-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.1-1PGDG.rhel10.3.x86_64.rpm pgdg 2.4.1 42.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_stat_monitor_16-2.4.1-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.1-1PGDG.rhel10.2.x86_64.rpm pgdg 2.4.1 42.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_stat_monitor_16-2.4.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.1-1PGDG.rhel10.1.x86_64.rpm pgdg 2.4.1 42.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_stat_monitor_16-2.4.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.0-4PGDG.rhel10.3.x86_64.rpm pgdg 2.4.0 42.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_stat_monitor_16-2.4.0-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.0-4PGDG.rhel10.2.x86_64.rpm pgdg 2.4.0 42.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_stat_monitor_16-2.4.0-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.0-4PGDG.rhel10.1.x86_64.rpm pgdg 2.4.0 42.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_stat_monitor_16-2.4.0-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.0-1PGSTY.el10.x86_64.rpm pigsty 2.4.0 83.1KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_stat_monitor_16-2.4.0-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.4.0 42.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_stat_monitor_16-2.4.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.4.0 42.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_stat_monitor_16-2.4.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.3.2-1PGDG.rhel10.2.x86_64.rpm pgdg 2.3.2 42.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_stat_monitor_16-2.3.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.3.2-1PGDG.rhel10.1.x86_64.rpm pgdg 2.3.2 42.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_stat_monitor_16-2.3.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.3.2-1PGDG.rhel10.0.x86_64.rpm pgdg 2.3.2 42.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_stat_monitor_16-2.3.2-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.3.1-1PGDGrhel10.1.x86_64.rpm pgdg 2.3.1 42.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_stat_monitor_16-2.3.1-1PGDGrhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.3.1-1PGDGrhel10.0.x86_64.rpm pgdg 2.3.1 42.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_stat_monitor_16-2.3.1-1PGDGrhel10.0.x86_64.rpm
@ el10.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.2.0-1PGDG.rhel10.x86_64.rpm pgdg 2.2.0 41.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_stat_monitor_16-2.2.0-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.1.1-1PGDG.rhel10.x86_64.rpm pgdg 2.1.1 41.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_stat_monitor_16-2.1.1-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.1-1PGDG.rhel10.3.aarch64.rpm pgdg 2.4.1 42.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_stat_monitor_16-2.4.1-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.1-1PGDG.rhel10.2.aarch64.rpm pgdg 2.4.1 42.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_stat_monitor_16-2.4.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.1-1PGDG.rhel10.1.aarch64.rpm pgdg 2.4.1 42.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_stat_monitor_16-2.4.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.0-4PGDG.rhel10.3.aarch64.rpm pgdg 2.4.0 43.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_stat_monitor_16-2.4.0-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.0-4PGDG.rhel10.2.aarch64.rpm pgdg 2.4.0 43.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_stat_monitor_16-2.4.0-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.0-4PGDG.rhel10.1.aarch64.rpm pgdg 2.4.0 43.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_stat_monitor_16-2.4.0-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.0-1PGSTY.el10.aarch64.rpm pigsty 2.4.0 82.6KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_stat_monitor_16-2.4.0-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.4.0 42.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_stat_monitor_16-2.4.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.4.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.4.0 42.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_stat_monitor_16-2.4.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.3.2-1PGDG.rhel10.2.aarch64.rpm pgdg 2.3.2 42.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_stat_monitor_16-2.3.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.3.2-1PGDG.rhel10.1.aarch64.rpm pgdg 2.3.2 42.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_stat_monitor_16-2.3.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.3.2-1PGDG.rhel10.0.aarch64.rpm pgdg 2.3.2 42.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_stat_monitor_16-2.3.2-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.3.1-1PGDGrhel10.1.aarch64.rpm pgdg 2.3.1 41.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_stat_monitor_16-2.3.1-1PGDGrhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.3.1-1PGDGrhel10.0.aarch64.rpm pgdg 2.3.1 41.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_stat_monitor_16-2.3.1-1PGDGrhel10.0.aarch64.rpm
@ el10.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.2.0-1PGDG.rhel10.aarch64.rpm pgdg 2.2.0 41.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_stat_monitor_16-2.2.0-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 16 pg_stat_monitor_16 pg_stat_monitor_16-2.1.1-1PGDG.rhel10.aarch64.rpm pgdg 2.1.1 40.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_stat_monitor_16-2.1.1-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-stat-monitor postgresql-16-pg-stat-monitor_2.4.1-1PGSTY~bookworm_amd64.deb pigsty 2.4.1 72.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-stat-monitor/postgresql-16-pg-stat-monitor_2.4.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-stat-monitor postgresql-16-pg-stat-monitor_2.4.1-1PGSTY~bookworm_arm64.deb pigsty 2.4.1 70.6KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-stat-monitor/postgresql-16-pg-stat-monitor_2.4.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-stat-monitor postgresql-16-pg-stat-monitor_2.4.1-1PGSTY~trixie_amd64.deb pigsty 2.4.1 72.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-stat-monitor/postgresql-16-pg-stat-monitor_2.4.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-stat-monitor postgresql-16-pg-stat-monitor_2.4.1-1PGSTY~trixie_arm64.deb pigsty 2.4.1 71.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-stat-monitor/postgresql-16-pg-stat-monitor_2.4.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-stat-monitor postgresql-16-pg-stat-monitor_2.4.1-1PGSTY~jammy_amd64.deb pigsty 2.4.1 82.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-stat-monitor/postgresql-16-pg-stat-monitor_2.4.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-stat-monitor postgresql-16-pg-stat-monitor_2.4.1-1PGSTY~jammy_arm64.deb pigsty 2.4.1 81.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-stat-monitor/postgresql-16-pg-stat-monitor_2.4.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-stat-monitor postgresql-16-pg-stat-monitor_2.4.1-1PGSTY~noble_amd64.deb pigsty 2.4.1 73.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-stat-monitor/postgresql-16-pg-stat-monitor_2.4.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-stat-monitor postgresql-16-pg-stat-monitor_2.4.1-1PGSTY~noble_arm64.deb pigsty 2.4.1 73.1KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-stat-monitor/postgresql-16-pg-stat-monitor_2.4.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-stat-monitor postgresql-16-pg-stat-monitor_2.4.1-1PGSTY~resolute_amd64.deb pigsty 2.4.1 72.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-stat-monitor/postgresql-16-pg-stat-monitor_2.4.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-stat-monitor postgresql-16-pg-stat-monitor_2.4.1-1PGSTY~resolute_arm64.deb pigsty 2.4.1 72.2KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-stat-monitor/postgresql-16-pg-stat-monitor_2.4.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.1-1PGDG.rhel8.10.x86_64.rpm pgdg 2.4.1 44.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_stat_monitor_15-2.4.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.0-4PGDG.rhel8.10.x86_64.rpm pgdg 2.4.0 43.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_stat_monitor_15-2.4.0-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.0-1PGSTY.el8.x86_64.rpm pigsty 2.4.0 82.6KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_stat_monitor_15-2.4.0-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.4.0 43.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_stat_monitor_15-2.4.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.3.2-1PGDG.rhel8.10.x86_64.rpm pgdg 2.3.2 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_stat_monitor_15-2.3.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.3.1-1PGDG.rhel8.10.x86_64.rpm pgdg 2.3.1 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_stat_monitor_15-2.3.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.2.0-1PGDG.rhel8.x86_64.rpm pgdg 2.2.0 43.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_stat_monitor_15-2.2.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.1.1-1PGDG.rhel8.x86_64.rpm pgdg 2.1.1 42.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_stat_monitor_15-2.1.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.1.0-1PGDG.rhel8.x86_64.rpm pgdg 2.1.0 41.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_stat_monitor_15-2.1.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.0.4-1PGDG.rhel8.x86_64.rpm pgdg 2.0.4 39.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_stat_monitor_15-2.0.4-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.0.1-1PGDG.rhel8.x86_64.rpm pgdg 2.0.1 39.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_stat_monitor_15-2.0.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-1.1.0-1.rhel8.x86_64.rpm pgdg 1.1.0 87.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_stat_monitor_15-1.1.0-1.rhel8.x86_64.rpm
@ el8.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.1-1PGDG.rhel8.10.aarch64.rpm pgdg 2.4.1 43.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_stat_monitor_15-2.4.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.0-4PGDG.rhel8.10.aarch64.rpm pgdg 2.4.0 43.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_stat_monitor_15-2.4.0-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.0-1PGSTY.el8.aarch64.rpm pigsty 2.4.0 81.1KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_stat_monitor_15-2.4.0-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.4.0 42.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_stat_monitor_15-2.4.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.3.2-1PGDG.rhel8.10.aarch64.rpm pgdg 2.3.2 42.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_stat_monitor_15-2.3.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.3.1-1PGDG.rhel8.10.aarch64.rpm pgdg 2.3.1 42.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_stat_monitor_15-2.3.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.2.0-1PGDG.rhel8.aarch64.rpm pgdg 2.2.0 41.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_stat_monitor_15-2.2.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.1.1-1PGDG.rhel8.aarch64.rpm pgdg 2.1.1 41.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_stat_monitor_15-2.1.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.1.0-1PGDG.rhel8.aarch64.rpm pgdg 2.1.0 39.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_stat_monitor_15-2.1.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.0.4-1PGDG.rhel8.aarch64.rpm pgdg 2.0.4 38.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_stat_monitor_15-2.0.4-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.0.1-1PGDG.rhel8.aarch64.rpm pgdg 2.0.1 37.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_stat_monitor_15-2.0.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-1.1.0-1.rhel8.aarch64.rpm pgdg 1.1.0 84.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_stat_monitor_15-1.1.0-1.rhel8.aarch64.rpm
@ el9.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.1-1PGDG.rhel9.9.x86_64.rpm pgdg 2.4.1 43.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_stat_monitor_15-2.4.1-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.1-1PGDG.rhel9.8.x86_64.rpm pgdg 2.4.1 43.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_stat_monitor_15-2.4.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.1-1PGDG.rhel9.7.x86_64.rpm pgdg 2.4.1 43.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_stat_monitor_15-2.4.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.0-4PGDG.rhel9.9.x86_64.rpm pgdg 2.4.0 42.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_stat_monitor_15-2.4.0-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.0-4PGDG.rhel9.8.x86_64.rpm pgdg 2.4.0 42.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_stat_monitor_15-2.4.0-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.0-4PGDG.rhel9.7.x86_64.rpm pgdg 2.4.0 42.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_stat_monitor_15-2.4.0-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.0-1PGSTY.el9.x86_64.rpm pigsty 2.4.0 84.0KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_stat_monitor_15-2.4.0-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.4.0 42.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_stat_monitor_15-2.4.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.4.0 42.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_stat_monitor_15-2.4.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.3.2-1PGDG.rhel9.8.x86_64.rpm pgdg 2.3.2 43.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_stat_monitor_15-2.3.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.3.2-1PGDG.rhel9.7.x86_64.rpm pgdg 2.3.2 43.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_stat_monitor_15-2.3.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.3.2-1PGDG.rhel9.6.x86_64.rpm pgdg 2.3.2 43.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_stat_monitor_15-2.3.2-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.3.1-1PGDG.rhel9.7.x86_64.rpm pgdg 2.3.1 43.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_stat_monitor_15-2.3.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.3.1-1PGDG.rhel9.6.x86_64.rpm pgdg 2.3.1 43.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_stat_monitor_15-2.3.1-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.2.0-1PGDG.rhel9.x86_64.rpm pgdg 2.2.0 42.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_stat_monitor_15-2.2.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.1.1-1PGDG.rhel9.x86_64.rpm pgdg 2.1.1 42.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_stat_monitor_15-2.1.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.1.0-1PGDG.rhel9.x86_64.rpm pgdg 2.1.0 41.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_stat_monitor_15-2.1.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.0.4-1PGDG.rhel9.x86_64.rpm pgdg 2.0.4 40.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_stat_monitor_15-2.0.4-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.0.1-1PGDG.rhel9.x86_64.rpm pgdg 2.0.1 39.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_stat_monitor_15-2.0.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-1.1.0-1.rhel9.x86_64.rpm pgdg 1.1.0 88.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_stat_monitor_15-1.1.0-1.rhel9.x86_64.rpm
@ el9.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.1-1PGDG.rhel9.9.aarch64.rpm pgdg 2.4.1 43.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_stat_monitor_15-2.4.1-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.1-1PGDG.rhel9.8.aarch64.rpm pgdg 2.4.1 43.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_stat_monitor_15-2.4.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.1-1PGDG.rhel9.7.aarch64.rpm pgdg 2.4.1 43.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_stat_monitor_15-2.4.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.0-4PGDG.rhel9.9.aarch64.rpm pgdg 2.4.0 42.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_stat_monitor_15-2.4.0-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.0-4PGDG.rhel9.8.aarch64.rpm pgdg 2.4.0 42.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_stat_monitor_15-2.4.0-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.0-4PGDG.rhel9.7.aarch64.rpm pgdg 2.4.0 42.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_stat_monitor_15-2.4.0-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.0-1PGSTY.el9.aarch64.rpm pigsty 2.4.0 83.0KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_stat_monitor_15-2.4.0-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.4.0 42.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_stat_monitor_15-2.4.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.4.0 42.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_stat_monitor_15-2.4.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.3.2-1PGDG.rhel9.8.aarch64.rpm pgdg 2.3.2 43.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_stat_monitor_15-2.3.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.3.2-1PGDG.rhel9.7.aarch64.rpm pgdg 2.3.2 43.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_stat_monitor_15-2.3.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.3.2-1PGDG.rhel9.6.aarch64.rpm pgdg 2.3.2 43.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_stat_monitor_15-2.3.2-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.3.1-1PGDG.rhel9.7.aarch64.rpm pgdg 2.3.1 43.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_stat_monitor_15-2.3.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.3.1-1PGDG.rhel9.6.aarch64.rpm pgdg 2.3.1 43.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_stat_monitor_15-2.3.1-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.2.0-1PGDG.rhel9.aarch64.rpm pgdg 2.2.0 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_stat_monitor_15-2.2.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.1.1-1PGDG.rhel9.aarch64.rpm pgdg 2.1.1 41.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_stat_monitor_15-2.1.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.1.0-1PGDG.rhel9.aarch64.rpm pgdg 2.1.0 40.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_stat_monitor_15-2.1.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.0.4-1PGDG.rhel9.aarch64.rpm pgdg 2.0.4 38.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_stat_monitor_15-2.0.4-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.0.1-1PGDG.rhel9.aarch64.rpm pgdg 2.0.1 38.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_stat_monitor_15-2.0.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-1.1.0-1.rhel9.aarch64.rpm pgdg 1.1.0 87.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_stat_monitor_15-1.1.0-1.rhel9.aarch64.rpm
@ el10.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.1-1PGDG.rhel10.3.x86_64.rpm pgdg 2.4.1 43.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_stat_monitor_15-2.4.1-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.1-1PGDG.rhel10.2.x86_64.rpm pgdg 2.4.1 43.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_stat_monitor_15-2.4.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.1-1PGDG.rhel10.1.x86_64.rpm pgdg 2.4.1 43.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_stat_monitor_15-2.4.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.0-4PGDG.rhel10.3.x86_64.rpm pgdg 2.4.0 43.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_stat_monitor_15-2.4.0-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.0-4PGDG.rhel10.2.x86_64.rpm pgdg 2.4.0 43.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_stat_monitor_15-2.4.0-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.0-4PGDG.rhel10.1.x86_64.rpm pgdg 2.4.0 43.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_stat_monitor_15-2.4.0-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.0-1PGSTY.el10.x86_64.rpm pigsty 2.4.0 84.3KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_stat_monitor_15-2.4.0-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.4.0 42.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_stat_monitor_15-2.4.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.4.0 42.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_stat_monitor_15-2.4.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.3.2-1PGDG.rhel10.2.x86_64.rpm pgdg 2.3.2 43.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_stat_monitor_15-2.3.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.3.2-1PGDG.rhel10.1.x86_64.rpm pgdg 2.3.2 43.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_stat_monitor_15-2.3.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.3.2-1PGDG.rhel10.0.x86_64.rpm pgdg 2.3.2 44.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_stat_monitor_15-2.3.2-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.3.1-1PGDGrhel10.1.x86_64.rpm pgdg 2.3.1 43.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_stat_monitor_15-2.3.1-1PGDGrhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.3.1-1PGDGrhel10.0.x86_64.rpm pgdg 2.3.1 44.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_stat_monitor_15-2.3.1-1PGDGrhel10.0.x86_64.rpm
@ el10.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.2.0-1PGDG.rhel10.x86_64.rpm pgdg 2.2.0 43.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_stat_monitor_15-2.2.0-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.1.1-1PGDG.rhel10.x86_64.rpm pgdg 2.1.1 42.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_stat_monitor_15-2.1.1-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.1-1PGDG.rhel10.3.aarch64.rpm pgdg 2.4.1 43.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_stat_monitor_15-2.4.1-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.1-1PGDG.rhel10.2.aarch64.rpm pgdg 2.4.1 43.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_stat_monitor_15-2.4.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.1-1PGDG.rhel10.1.aarch64.rpm pgdg 2.4.1 43.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_stat_monitor_15-2.4.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.0-4PGDG.rhel10.3.aarch64.rpm pgdg 2.4.0 43.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_stat_monitor_15-2.4.0-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.0-4PGDG.rhel10.2.aarch64.rpm pgdg 2.4.0 43.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_stat_monitor_15-2.4.0-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.0-4PGDG.rhel10.1.aarch64.rpm pgdg 2.4.0 43.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_stat_monitor_15-2.4.0-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.0-1PGSTY.el10.aarch64.rpm pigsty 2.4.0 83.8KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_stat_monitor_15-2.4.0-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.4.0 42.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_stat_monitor_15-2.4.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.4.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.4.0 42.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_stat_monitor_15-2.4.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.3.2-1PGDG.rhel10.2.aarch64.rpm pgdg 2.3.2 43.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_stat_monitor_15-2.3.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.3.2-1PGDG.rhel10.1.aarch64.rpm pgdg 2.3.2 43.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_stat_monitor_15-2.3.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.3.2-1PGDG.rhel10.0.aarch64.rpm pgdg 2.3.2 43.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_stat_monitor_15-2.3.2-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.3.1-1PGDGrhel10.1.aarch64.rpm pgdg 2.3.1 43.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_stat_monitor_15-2.3.1-1PGDGrhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.3.1-1PGDGrhel10.0.aarch64.rpm pgdg 2.3.1 43.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_stat_monitor_15-2.3.1-1PGDGrhel10.0.aarch64.rpm
@ el10.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.2.0-1PGDG.rhel10.aarch64.rpm pgdg 2.2.0 42.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_stat_monitor_15-2.2.0-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 15 pg_stat_monitor_15 pg_stat_monitor_15-2.1.1-1PGDG.rhel10.aarch64.rpm pgdg 2.1.1 42.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_stat_monitor_15-2.1.1-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-stat-monitor postgresql-15-pg-stat-monitor_2.4.1-1PGSTY~bookworm_amd64.deb pigsty 2.4.1 73.0KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-stat-monitor/postgresql-15-pg-stat-monitor_2.4.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-stat-monitor postgresql-15-pg-stat-monitor_2.4.1-1PGSTY~bookworm_arm64.deb pigsty 2.4.1 71.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-stat-monitor/postgresql-15-pg-stat-monitor_2.4.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-stat-monitor postgresql-15-pg-stat-monitor_2.4.1-1PGSTY~trixie_amd64.deb pigsty 2.4.1 73.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-stat-monitor/postgresql-15-pg-stat-monitor_2.4.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-stat-monitor postgresql-15-pg-stat-monitor_2.4.1-1PGSTY~trixie_arm64.deb pigsty 2.4.1 72.0KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-stat-monitor/postgresql-15-pg-stat-monitor_2.4.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-stat-monitor postgresql-15-pg-stat-monitor_2.4.1-1PGSTY~jammy_amd64.deb pigsty 2.4.1 83.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-stat-monitor/postgresql-15-pg-stat-monitor_2.4.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-stat-monitor postgresql-15-pg-stat-monitor_2.4.1-1PGSTY~jammy_arm64.deb pigsty 2.4.1 82.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-stat-monitor/postgresql-15-pg-stat-monitor_2.4.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-stat-monitor postgresql-15-pg-stat-monitor_2.4.1-1PGSTY~noble_amd64.deb pigsty 2.4.1 74.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-stat-monitor/postgresql-15-pg-stat-monitor_2.4.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-stat-monitor postgresql-15-pg-stat-monitor_2.4.1-1PGSTY~noble_arm64.deb pigsty 2.4.1 74.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-stat-monitor/postgresql-15-pg-stat-monitor_2.4.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-stat-monitor postgresql-15-pg-stat-monitor_2.4.1-1PGSTY~resolute_amd64.deb pigsty 2.4.1 73.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-stat-monitor/postgresql-15-pg-stat-monitor_2.4.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-stat-monitor postgresql-15-pg-stat-monitor_2.4.1-1PGSTY~resolute_arm64.deb pigsty 2.4.1 73.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-stat-monitor/postgresql-15-pg-stat-monitor_2.4.1-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pg_stat_monitor` 扩展的 RPM / DEB 包：

```bash
pig build pkg pg_stat_monitor         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pg_stat_monitor` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pg_stat_monitor
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_stat_monitor -v 19  # PG 19
pig ext install -y pg_stat_monitor -v 18  # PG 18
pig ext install -y pg_stat_monitor -v 17  # PG 17
pig ext install -y pg_stat_monitor -v 16  # PG 16
pig ext install -y pg_stat_monitor -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_stat_monitor_19       # PG 19
dnf install -y pg_stat_monitor_18       # PG 18
dnf install -y pg_stat_monitor_17       # PG 17
dnf install -y pg_stat_monitor_16       # PG 16
dnf install -y pg_stat_monitor_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-stat-monitor   # PG 19
apt install -y postgresql-18-pg-stat-monitor   # PG 18
apt install -y postgresql-17-pg-stat-monitor   # PG 17
apt install -y postgresql-16-pg-stat-monitor   # PG 16
apt install -y postgresql-15-pg-stat-monitor   # PG 15
```


**预加载配置**：

```ini
shared_preload_libraries = 'pg_stat_monitor'
```


**创建扩展**：

```sql
CREATE EXTENSION "pg_stat_monitor";
```




## 用法

> [pg_stat_monitor: PostgreSQL 查询性能监控工具](https://github.com/percona/pg_stat_monitor)

pg_stat_monitor 是 `pg_stat_statements` 的高级替代方案，它将统计信息聚合到可配置的时间桶中，提供查询来源信息、实际参数捕获和查询计划详情。

### 查询统计信息

```sql
-- 基本查询监控
SELECT application_name, userid::regrole AS user_name,
       datname AS database_name, substr(query, 0, 50) AS query,
       calls, client_ip
FROM pg_stat_monitor;

-- 基于时间桶的分析
SELECT bucket, bucket_start_time, query, calls,
       mean_exec_time, total_exec_time
FROM pg_stat_monitor
ORDER BY total_exec_time DESC;

-- 显示查询计划
SELECT query, query_plan FROM pg_stat_monitor
WHERE query_plan IS NOT NULL;
```

### 主要特性

- **时间桶**：统计信息按可配置的时间间隔分组，提供更精确的分析
- **客户端 IP 追踪**：每个查询记录发起的客户端 IP 地址
- **实际参数**：可选捕获真实查询参数值而非占位符
- **查询计划**：每个查询附带其实际执行计划
- **热点查询追踪**：识别每个时间桶中最耗资源的查询
- **直方图支持**：通过直方图函数提供时间分布可视化

### 函数

```sql
-- 重置所有统计信息
SELECT pg_stat_monitor_reset();

-- 查看内部信息
SELECT * FROM pg_stat_monitor_info;
```

### 配置

关键参数（在 `postgresql.conf` 中设置）：

| 参数 | 描述 |
|-----------|-------------|
| `pg_stat_monitor.pgsm_max` | 最大追踪语句数 |
| `pg_stat_monitor.pgsm_query_max_len` | 最大查询长度 |
| `pg_stat_monitor.pgsm_bucket_time` | 时间桶持续时间（秒） |
| `pg_stat_monitor.pgsm_max_buckets` | 最大时间桶数量 |
| `pg_stat_monitor.pgsm_enable_query_plan` | 启用查询计划捕获 |
| `pg_stat_monitor.pgsm_track` | 追踪级别：`top`、`all` 或 `none` |
