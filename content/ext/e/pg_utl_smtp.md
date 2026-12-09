---
title: "pg_utl_smtp"
linkTitle: "pg_utl_smtp"
description: "Oracle UTL_SMTP 兼容扩展（基于 plperlu）"
weight: 9290
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/hexacluster/pg_utl_smtp">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">hexacluster/pg_utl_smtp</div>
    <div class="ext-card__desc">https://github.com/hexacluster/pg_utl_smtp</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pg_utl_smtp-2.0.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pg_utl_smtp-2.0.tar.gz</div>
    <div class="ext-card__desc">pg_utl_smtp-2.0.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_utl_smtp`**](/ext/e/pg_utl_smtp) | `2.0.0` | <a class="ext-badge ext-badge--cate sim" href="/ext/cate/sim">SIM</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang sql" href="/ext/language#sql">SQL</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 9290  | [**`pg_utl_smtp`**](/ext/e/pg_utl_smtp) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `utl_smtp` |
{.ext-table .wide .expand}

| **相关扩展** | [`plperlu`](/ext/e/plperlu) [`pg_smtp_client`](/ext/e/pg_smtp_client) [`omni_email`](/ext/e/omni_email) [`orafce`](/ext/e/orafce) [`pg_html5_email_address`](/ext/e/pg_html5_email_address) [`emailaddr`](/ext/e/emailaddr) [`pg_dbms_metadata`](/ext/e/pg_dbms_metadata) [`pg_dbms_lock`](/ext/e/pg_dbms_lock) [`pg_dbms_job`](/ext/e/pg_dbms_job) [`pg_dbms_errlog`](/ext/e/pg_dbms_errlog) [`db2fce`](/ext/e/db2fce) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> TLS: plperlu, Net::SMTP, IO::Socket::SSL.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#sim) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.0.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_utl_smtp` | `plperlu` |
| [**RPM**](/ext/rpm#sim) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_utl_smtp_$v` | `postgresql$v-plperl`, `perl(IO::Socket::SSL)` |
| [**DEB**](/ext/deb#sim) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.0.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-utl-smtp` | `postgresql-plperl-$v`, `libio-socket-ssl-perl` |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 |
| el9.x86_64 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 8 | AVAIL PGDG 2.0 8 | AVAIL PGDG 2.0 8 | AVAIL PGDG 2.0 8 |
| el9.aarch64 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 8 | AVAIL PGDG 2.0 8 | AVAIL PGDG 2.0 8 | AVAIL PGDG 2.0 8 |
| el10.x86_64 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 8 | AVAIL PGDG 2.0 8 | AVAIL PGDG 2.0 8 | AVAIL PGDG 2.0 8 |
| el10.aarch64 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 8 | AVAIL PGDG 2.0 8 | AVAIL PGDG 2.0 8 | AVAIL PGDG 2.0 8 |
| d12.x86_64 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 |
| d12.aarch64 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 |
| d13.x86_64 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 |
| d13.aarch64 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 |
| u22.x86_64 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 |
| u22.aarch64 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 |
| u24.x86_64 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 |
| u24.aarch64 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 |
| u26.x86_64 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 |
| u26.aarch64 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 | AVAIL PIGSTY 2.0.0 1 |
@ el9.x86_64 19 pg_utl_smtp_19 pg_utl_smtp_19-2.0-2PGDG.rhel9.9.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_utl_smtp_19-2.0-2PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 19 pg_utl_smtp_19 pg_utl_smtp_19-2.0-2PGDG.rhel9.8.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_utl_smtp_19-2.0-2PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 19 pg_utl_smtp_19 pg_utl_smtp_19-2.0-2PGDG.rhel9.7.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_utl_smtp_19-2.0-2PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 19 pg_utl_smtp_19 pg_utl_smtp_19-2.0-2PGDG.rhel9.9.noarch.rpm pgdg 2.0 19.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_utl_smtp_19-2.0-2PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 19 pg_utl_smtp_19 pg_utl_smtp_19-2.0-2PGDG.rhel9.8.noarch.rpm pgdg 2.0 19.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_utl_smtp_19-2.0-2PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 19 pg_utl_smtp_19 pg_utl_smtp_19-2.0-2PGDG.rhel9.7.noarch.rpm pgdg 2.0 19.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_utl_smtp_19-2.0-2PGDG.rhel9.7.noarch.rpm
@ el10.x86_64 19 pg_utl_smtp_19 pg_utl_smtp_19-2.0-2PGDG.rhel10.3.noarch.rpm pgdg 2.0 19.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_utl_smtp_19-2.0-2PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 19 pg_utl_smtp_19 pg_utl_smtp_19-2.0-2PGDG.rhel10.2.noarch.rpm pgdg 2.0 19.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_utl_smtp_19-2.0-2PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 19 pg_utl_smtp_19 pg_utl_smtp_19-2.0-2PGDG.rhel10.1.noarch.rpm pgdg 2.0 19.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_utl_smtp_19-2.0-2PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 19 pg_utl_smtp_19 pg_utl_smtp_19-2.0-2PGDG.rhel10.3.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_utl_smtp_19-2.0-2PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 19 pg_utl_smtp_19 pg_utl_smtp_19-2.0-2PGDG.rhel10.2.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_utl_smtp_19-2.0-2PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 19 pg_utl_smtp_19 pg_utl_smtp_19-2.0-2PGDG.rhel10.1.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_utl_smtp_19-2.0-2PGDG.rhel10.1.noarch.rpm
@ d12.x86_64 19 postgresql-19-utl-smtp postgresql-19-utl-smtp_2.0.0-1PGSTY~bookworm_all.deb pigsty 2.0.0 14.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-utl-smtp/postgresql-19-utl-smtp_2.0.0-1PGSTY~bookworm_all.deb
@ d12.aarch64 19 postgresql-19-utl-smtp postgresql-19-utl-smtp_2.0.0-1PGSTY~bookworm_all.deb pigsty 2.0.0 14.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-utl-smtp/postgresql-19-utl-smtp_2.0.0-1PGSTY~bookworm_all.deb
@ d13.x86_64 19 postgresql-19-utl-smtp postgresql-19-utl-smtp_2.0.0-1PGSTY~trixie_all.deb pigsty 2.0.0 14.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-utl-smtp/postgresql-19-utl-smtp_2.0.0-1PGSTY~trixie_all.deb
@ d13.aarch64 19 postgresql-19-utl-smtp postgresql-19-utl-smtp_2.0.0-1PGSTY~trixie_all.deb pigsty 2.0.0 14.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-utl-smtp/postgresql-19-utl-smtp_2.0.0-1PGSTY~trixie_all.deb
@ u22.x86_64 19 postgresql-19-utl-smtp postgresql-19-utl-smtp_2.0.0-1PGSTY~jammy_all.deb pigsty 2.0.0 13.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-utl-smtp/postgresql-19-utl-smtp_2.0.0-1PGSTY~jammy_all.deb
@ u22.aarch64 19 postgresql-19-utl-smtp postgresql-19-utl-smtp_2.0.0-1PGSTY~jammy_all.deb pigsty 2.0.0 13.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-utl-smtp/postgresql-19-utl-smtp_2.0.0-1PGSTY~jammy_all.deb
@ u24.x86_64 19 postgresql-19-utl-smtp postgresql-19-utl-smtp_2.0.0-1PGSTY~noble_all.deb pigsty 2.0.0 13.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-utl-smtp/postgresql-19-utl-smtp_2.0.0-1PGSTY~noble_all.deb
@ u24.aarch64 19 postgresql-19-utl-smtp postgresql-19-utl-smtp_2.0.0-1PGSTY~noble_all.deb pigsty 2.0.0 13.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-utl-smtp/postgresql-19-utl-smtp_2.0.0-1PGSTY~noble_all.deb
@ u26.x86_64 19 postgresql-19-utl-smtp postgresql-19-utl-smtp_2.0.0-1PGSTY~resolute_all.deb pigsty 2.0.0 13.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-utl-smtp/postgresql-19-utl-smtp_2.0.0-1PGSTY~resolute_all.deb
@ u26.aarch64 19 postgresql-19-utl-smtp postgresql-19-utl-smtp_2.0.0-1PGSTY~resolute_all.deb pigsty 2.0.0 13.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-utl-smtp/postgresql-19-utl-smtp_2.0.0-1PGSTY~resolute_all.deb
@ el8.x86_64 18 pg_utl_smtp_18 pg_utl_smtp_18-2.0-2PGDG.rhel8.10.noarch.rpm pgdg 2.0 19.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_utl_smtp_18-2.0-2PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 18 pg_utl_smtp_18 pg_utl_smtp_18-2.0-1PGDG.rhel8.10.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_utl_smtp_18-2.0-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 18 pg_utl_smtp_18 pg_utl_smtp_18-1.0-2PGDG.rhel8.10.noarch.rpm pgdg 1.0 12.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_utl_smtp_18-1.0-2PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 18 pg_utl_smtp_18 pg_utl_smtp_18-2.0-2PGDG.rhel8.10.noarch.rpm pgdg 2.0 19.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_utl_smtp_18-2.0-2PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 18 pg_utl_smtp_18 pg_utl_smtp_18-2.0-1PGDG.rhel8.10.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_utl_smtp_18-2.0-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 18 pg_utl_smtp_18 pg_utl_smtp_18-1.0-2PGDG.rhel8.10.noarch.rpm pgdg 1.0 12.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_utl_smtp_18-1.0-2PGDG.rhel8.10.noarch.rpm
@ el9.x86_64 18 pg_utl_smtp_18 pg_utl_smtp_18-2.0-2PGDG.rhel9.9.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_utl_smtp_18-2.0-2PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 18 pg_utl_smtp_18 pg_utl_smtp_18-2.0-2PGDG.rhel9.8.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_utl_smtp_18-2.0-2PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 18 pg_utl_smtp_18 pg_utl_smtp_18-2.0-2PGDG.rhel9.7.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_utl_smtp_18-2.0-2PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 18 pg_utl_smtp_18 pg_utl_smtp_18-2.0-1PGDG.rhel9.8.noarch.rpm pgdg 2.0 19.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_utl_smtp_18-2.0-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 18 pg_utl_smtp_18 pg_utl_smtp_18-2.0-1PGDG.rhel9.7.noarch.rpm pgdg 2.0 19.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_utl_smtp_18-2.0-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 18 pg_utl_smtp_18 pg_utl_smtp_18-1.0-2PGDG.rhel9.8.noarch.rpm pgdg 1.0 12.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_utl_smtp_18-1.0-2PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 18 pg_utl_smtp_18 pg_utl_smtp_18-1.0-2PGDG.rhel9.7.noarch.rpm pgdg 1.0 12.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_utl_smtp_18-1.0-2PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 18 pg_utl_smtp_18 pg_utl_smtp_18-1.0-2PGDG.rhel9.6.noarch.rpm pgdg 1.0 12.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_utl_smtp_18-1.0-2PGDG.rhel9.6.noarch.rpm
@ el9.aarch64 18 pg_utl_smtp_18 pg_utl_smtp_18-2.0-2PGDG.rhel9.9.noarch.rpm pgdg 2.0 19.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_utl_smtp_18-2.0-2PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 18 pg_utl_smtp_18 pg_utl_smtp_18-2.0-2PGDG.rhel9.8.noarch.rpm pgdg 2.0 19.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_utl_smtp_18-2.0-2PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 18 pg_utl_smtp_18 pg_utl_smtp_18-2.0-2PGDG.rhel9.7.noarch.rpm pgdg 2.0 19.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_utl_smtp_18-2.0-2PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 18 pg_utl_smtp_18 pg_utl_smtp_18-2.0-1PGDG.rhel9.8.noarch.rpm pgdg 2.0 19.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_utl_smtp_18-2.0-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 18 pg_utl_smtp_18 pg_utl_smtp_18-2.0-1PGDG.rhel9.7.noarch.rpm pgdg 2.0 19.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_utl_smtp_18-2.0-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 18 pg_utl_smtp_18 pg_utl_smtp_18-1.0-2PGDG.rhel9.8.noarch.rpm pgdg 1.0 12.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_utl_smtp_18-1.0-2PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 18 pg_utl_smtp_18 pg_utl_smtp_18-1.0-2PGDG.rhel9.7.noarch.rpm pgdg 1.0 12.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_utl_smtp_18-1.0-2PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 18 pg_utl_smtp_18 pg_utl_smtp_18-1.0-2PGDG.rhel9.6.noarch.rpm pgdg 1.0 12.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_utl_smtp_18-1.0-2PGDG.rhel9.6.noarch.rpm
@ el10.x86_64 18 pg_utl_smtp_18 pg_utl_smtp_18-2.0-2PGDG.rhel10.3.noarch.rpm pgdg 2.0 19.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_utl_smtp_18-2.0-2PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 18 pg_utl_smtp_18 pg_utl_smtp_18-2.0-2PGDG.rhel10.2.noarch.rpm pgdg 2.0 19.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_utl_smtp_18-2.0-2PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 18 pg_utl_smtp_18 pg_utl_smtp_18-2.0-2PGDG.rhel10.1.noarch.rpm pgdg 2.0 19.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_utl_smtp_18-2.0-2PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 18 pg_utl_smtp_18 pg_utl_smtp_18-2.0-1PGDG.rhel10.2.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_utl_smtp_18-2.0-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 18 pg_utl_smtp_18 pg_utl_smtp_18-2.0-1PGDG.rhel10.1.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_utl_smtp_18-2.0-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 18 pg_utl_smtp_18 pg_utl_smtp_18-1.0-2PGDG.rhel10.2.noarch.rpm pgdg 1.0 12.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_utl_smtp_18-1.0-2PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 18 pg_utl_smtp_18 pg_utl_smtp_18-1.0-2PGDG.rhel10.1.noarch.rpm pgdg 1.0 12.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_utl_smtp_18-1.0-2PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 18 pg_utl_smtp_18 pg_utl_smtp_18-1.0-2PGDG.rhel10.0.noarch.rpm pgdg 1.0 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_utl_smtp_18-1.0-2PGDG.rhel10.0.noarch.rpm
@ el10.aarch64 18 pg_utl_smtp_18 pg_utl_smtp_18-2.0-2PGDG.rhel10.3.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_utl_smtp_18-2.0-2PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 18 pg_utl_smtp_18 pg_utl_smtp_18-2.0-2PGDG.rhel10.2.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_utl_smtp_18-2.0-2PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 18 pg_utl_smtp_18 pg_utl_smtp_18-2.0-2PGDG.rhel10.1.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_utl_smtp_18-2.0-2PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 18 pg_utl_smtp_18 pg_utl_smtp_18-2.0-1PGDG.rhel10.2.noarch.rpm pgdg 2.0 19.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_utl_smtp_18-2.0-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 18 pg_utl_smtp_18 pg_utl_smtp_18-2.0-1PGDG.rhel10.1.noarch.rpm pgdg 2.0 19.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_utl_smtp_18-2.0-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 18 pg_utl_smtp_18 pg_utl_smtp_18-1.0-2PGDG.rhel10.2.noarch.rpm pgdg 1.0 12.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_utl_smtp_18-1.0-2PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 18 pg_utl_smtp_18 pg_utl_smtp_18-1.0-2PGDG.rhel10.1.noarch.rpm pgdg 1.0 12.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_utl_smtp_18-1.0-2PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 18 pg_utl_smtp_18 pg_utl_smtp_18-1.0-2PGDG.rhel10.0.noarch.rpm pgdg 1.0 12.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_utl_smtp_18-1.0-2PGDG.rhel10.0.noarch.rpm
@ d12.x86_64 18 postgresql-18-utl-smtp postgresql-18-utl-smtp_2.0.0-1PGSTY~bookworm_all.deb pigsty 2.0.0 14.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-utl-smtp/postgresql-18-utl-smtp_2.0.0-1PGSTY~bookworm_all.deb
@ d12.aarch64 18 postgresql-18-utl-smtp postgresql-18-utl-smtp_2.0.0-1PGSTY~bookworm_all.deb pigsty 2.0.0 14.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-utl-smtp/postgresql-18-utl-smtp_2.0.0-1PGSTY~bookworm_all.deb
@ d13.x86_64 18 postgresql-18-utl-smtp postgresql-18-utl-smtp_2.0.0-1PGSTY~trixie_all.deb pigsty 2.0.0 14.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-utl-smtp/postgresql-18-utl-smtp_2.0.0-1PGSTY~trixie_all.deb
@ d13.aarch64 18 postgresql-18-utl-smtp postgresql-18-utl-smtp_2.0.0-1PGSTY~trixie_all.deb pigsty 2.0.0 14.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-utl-smtp/postgresql-18-utl-smtp_2.0.0-1PGSTY~trixie_all.deb
@ u22.x86_64 18 postgresql-18-utl-smtp postgresql-18-utl-smtp_2.0.0-1PGSTY~jammy_all.deb pigsty 2.0.0 13.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-utl-smtp/postgresql-18-utl-smtp_2.0.0-1PGSTY~jammy_all.deb
@ u22.aarch64 18 postgresql-18-utl-smtp postgresql-18-utl-smtp_2.0.0-1PGSTY~jammy_all.deb pigsty 2.0.0 13.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-utl-smtp/postgresql-18-utl-smtp_2.0.0-1PGSTY~jammy_all.deb
@ u24.x86_64 18 postgresql-18-utl-smtp postgresql-18-utl-smtp_2.0.0-1PGSTY~noble_all.deb pigsty 2.0.0 13.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-utl-smtp/postgresql-18-utl-smtp_2.0.0-1PGSTY~noble_all.deb
@ u24.aarch64 18 postgresql-18-utl-smtp postgresql-18-utl-smtp_2.0.0-1PGSTY~noble_all.deb pigsty 2.0.0 13.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-utl-smtp/postgresql-18-utl-smtp_2.0.0-1PGSTY~noble_all.deb
@ u26.x86_64 18 postgresql-18-utl-smtp postgresql-18-utl-smtp_2.0.0-1PGSTY~resolute_all.deb pigsty 2.0.0 13.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-utl-smtp/postgresql-18-utl-smtp_2.0.0-1PGSTY~resolute_all.deb
@ u26.aarch64 18 postgresql-18-utl-smtp postgresql-18-utl-smtp_2.0.0-1PGSTY~resolute_all.deb pigsty 2.0.0 13.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-utl-smtp/postgresql-18-utl-smtp_2.0.0-1PGSTY~resolute_all.deb
@ el8.x86_64 17 pg_utl_smtp_17 pg_utl_smtp_17-2.0-2PGDG.rhel8.10.noarch.rpm pgdg 2.0 19.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_utl_smtp_17-2.0-2PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 17 pg_utl_smtp_17 pg_utl_smtp_17-2.0-1PGDG.rhel8.10.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_utl_smtp_17-2.0-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 17 pg_utl_smtp_17 pg_utl_smtp_17-1.0-2PGDG.rhel8.10.noarch.rpm pgdg 1.0 12.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_utl_smtp_17-1.0-2PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 17 pg_utl_smtp_17 pg_utl_smtp_17-2.0-2PGDG.rhel8.10.noarch.rpm pgdg 2.0 19.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_utl_smtp_17-2.0-2PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 17 pg_utl_smtp_17 pg_utl_smtp_17-2.0-1PGDG.rhel8.10.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_utl_smtp_17-2.0-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 17 pg_utl_smtp_17 pg_utl_smtp_17-1.0-2PGDG.rhel8.10.noarch.rpm pgdg 1.0 12.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_utl_smtp_17-1.0-2PGDG.rhel8.10.noarch.rpm
@ el9.x86_64 17 pg_utl_smtp_17 pg_utl_smtp_17-2.0-2PGDG.rhel9.9.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_utl_smtp_17-2.0-2PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 17 pg_utl_smtp_17 pg_utl_smtp_17-2.0-2PGDG.rhel9.8.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_utl_smtp_17-2.0-2PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 17 pg_utl_smtp_17 pg_utl_smtp_17-2.0-2PGDG.rhel9.7.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_utl_smtp_17-2.0-2PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 17 pg_utl_smtp_17 pg_utl_smtp_17-2.0-1PGDG.rhel9.8.noarch.rpm pgdg 2.0 19.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_utl_smtp_17-2.0-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 17 pg_utl_smtp_17 pg_utl_smtp_17-2.0-1PGDG.rhel9.7.noarch.rpm pgdg 2.0 19.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_utl_smtp_17-2.0-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 17 pg_utl_smtp_17 pg_utl_smtp_17-1.0-2PGDG.rhel9.8.noarch.rpm pgdg 1.0 12.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_utl_smtp_17-1.0-2PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 17 pg_utl_smtp_17 pg_utl_smtp_17-1.0-2PGDG.rhel9.7.noarch.rpm pgdg 1.0 12.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_utl_smtp_17-1.0-2PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 17 pg_utl_smtp_17 pg_utl_smtp_17-1.0-2PGDG.rhel9.6.noarch.rpm pgdg 1.0 12.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_utl_smtp_17-1.0-2PGDG.rhel9.6.noarch.rpm
@ el9.aarch64 17 pg_utl_smtp_17 pg_utl_smtp_17-2.0-2PGDG.rhel9.9.noarch.rpm pgdg 2.0 19.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_utl_smtp_17-2.0-2PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 17 pg_utl_smtp_17 pg_utl_smtp_17-2.0-2PGDG.rhel9.8.noarch.rpm pgdg 2.0 19.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_utl_smtp_17-2.0-2PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 17 pg_utl_smtp_17 pg_utl_smtp_17-2.0-2PGDG.rhel9.7.noarch.rpm pgdg 2.0 19.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_utl_smtp_17-2.0-2PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 17 pg_utl_smtp_17 pg_utl_smtp_17-2.0-1PGDG.rhel9.8.noarch.rpm pgdg 2.0 19.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_utl_smtp_17-2.0-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 17 pg_utl_smtp_17 pg_utl_smtp_17-2.0-1PGDG.rhel9.7.noarch.rpm pgdg 2.0 19.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_utl_smtp_17-2.0-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 17 pg_utl_smtp_17 pg_utl_smtp_17-1.0-2PGDG.rhel9.8.noarch.rpm pgdg 1.0 12.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_utl_smtp_17-1.0-2PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 17 pg_utl_smtp_17 pg_utl_smtp_17-1.0-2PGDG.rhel9.7.noarch.rpm pgdg 1.0 12.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_utl_smtp_17-1.0-2PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 17 pg_utl_smtp_17 pg_utl_smtp_17-1.0-2PGDG.rhel9.6.noarch.rpm pgdg 1.0 12.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_utl_smtp_17-1.0-2PGDG.rhel9.6.noarch.rpm
@ el10.x86_64 17 pg_utl_smtp_17 pg_utl_smtp_17-2.0-2PGDG.rhel10.3.noarch.rpm pgdg 2.0 19.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_utl_smtp_17-2.0-2PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 17 pg_utl_smtp_17 pg_utl_smtp_17-2.0-2PGDG.rhel10.2.noarch.rpm pgdg 2.0 19.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_utl_smtp_17-2.0-2PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 17 pg_utl_smtp_17 pg_utl_smtp_17-2.0-2PGDG.rhel10.1.noarch.rpm pgdg 2.0 19.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_utl_smtp_17-2.0-2PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 17 pg_utl_smtp_17 pg_utl_smtp_17-2.0-1PGDG.rhel10.2.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_utl_smtp_17-2.0-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 17 pg_utl_smtp_17 pg_utl_smtp_17-2.0-1PGDG.rhel10.1.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_utl_smtp_17-2.0-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 17 pg_utl_smtp_17 pg_utl_smtp_17-1.0-2PGDG.rhel10.2.noarch.rpm pgdg 1.0 12.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_utl_smtp_17-1.0-2PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 17 pg_utl_smtp_17 pg_utl_smtp_17-1.0-2PGDG.rhel10.1.noarch.rpm pgdg 1.0 12.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_utl_smtp_17-1.0-2PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 17 pg_utl_smtp_17 pg_utl_smtp_17-1.0-2PGDG.rhel10.0.noarch.rpm pgdg 1.0 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_utl_smtp_17-1.0-2PGDG.rhel10.0.noarch.rpm
@ el10.aarch64 17 pg_utl_smtp_17 pg_utl_smtp_17-2.0-2PGDG.rhel10.3.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_utl_smtp_17-2.0-2PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 17 pg_utl_smtp_17 pg_utl_smtp_17-2.0-2PGDG.rhel10.2.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_utl_smtp_17-2.0-2PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 17 pg_utl_smtp_17 pg_utl_smtp_17-2.0-2PGDG.rhel10.1.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_utl_smtp_17-2.0-2PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 17 pg_utl_smtp_17 pg_utl_smtp_17-2.0-1PGDG.rhel10.2.noarch.rpm pgdg 2.0 19.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_utl_smtp_17-2.0-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 17 pg_utl_smtp_17 pg_utl_smtp_17-2.0-1PGDG.rhel10.1.noarch.rpm pgdg 2.0 19.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_utl_smtp_17-2.0-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 17 pg_utl_smtp_17 pg_utl_smtp_17-1.0-2PGDG.rhel10.2.noarch.rpm pgdg 1.0 12.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_utl_smtp_17-1.0-2PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 17 pg_utl_smtp_17 pg_utl_smtp_17-1.0-2PGDG.rhel10.1.noarch.rpm pgdg 1.0 12.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_utl_smtp_17-1.0-2PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 17 pg_utl_smtp_17 pg_utl_smtp_17-1.0-2PGDG.rhel10.0.noarch.rpm pgdg 1.0 12.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_utl_smtp_17-1.0-2PGDG.rhel10.0.noarch.rpm
@ d12.x86_64 17 postgresql-17-utl-smtp postgresql-17-utl-smtp_2.0.0-1PGSTY~bookworm_all.deb pigsty 2.0.0 14.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-utl-smtp/postgresql-17-utl-smtp_2.0.0-1PGSTY~bookworm_all.deb
@ d12.aarch64 17 postgresql-17-utl-smtp postgresql-17-utl-smtp_2.0.0-1PGSTY~bookworm_all.deb pigsty 2.0.0 14.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-utl-smtp/postgresql-17-utl-smtp_2.0.0-1PGSTY~bookworm_all.deb
@ d13.x86_64 17 postgresql-17-utl-smtp postgresql-17-utl-smtp_2.0.0-1PGSTY~trixie_all.deb pigsty 2.0.0 14.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-utl-smtp/postgresql-17-utl-smtp_2.0.0-1PGSTY~trixie_all.deb
@ d13.aarch64 17 postgresql-17-utl-smtp postgresql-17-utl-smtp_2.0.0-1PGSTY~trixie_all.deb pigsty 2.0.0 14.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-utl-smtp/postgresql-17-utl-smtp_2.0.0-1PGSTY~trixie_all.deb
@ u22.x86_64 17 postgresql-17-utl-smtp postgresql-17-utl-smtp_2.0.0-1PGSTY~jammy_all.deb pigsty 2.0.0 13.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-utl-smtp/postgresql-17-utl-smtp_2.0.0-1PGSTY~jammy_all.deb
@ u22.aarch64 17 postgresql-17-utl-smtp postgresql-17-utl-smtp_2.0.0-1PGSTY~jammy_all.deb pigsty 2.0.0 13.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-utl-smtp/postgresql-17-utl-smtp_2.0.0-1PGSTY~jammy_all.deb
@ u24.x86_64 17 postgresql-17-utl-smtp postgresql-17-utl-smtp_2.0.0-1PGSTY~noble_all.deb pigsty 2.0.0 13.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-utl-smtp/postgresql-17-utl-smtp_2.0.0-1PGSTY~noble_all.deb
@ u24.aarch64 17 postgresql-17-utl-smtp postgresql-17-utl-smtp_2.0.0-1PGSTY~noble_all.deb pigsty 2.0.0 13.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-utl-smtp/postgresql-17-utl-smtp_2.0.0-1PGSTY~noble_all.deb
@ u26.x86_64 17 postgresql-17-utl-smtp postgresql-17-utl-smtp_2.0.0-1PGSTY~resolute_all.deb pigsty 2.0.0 13.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-utl-smtp/postgresql-17-utl-smtp_2.0.0-1PGSTY~resolute_all.deb
@ u26.aarch64 17 postgresql-17-utl-smtp postgresql-17-utl-smtp_2.0.0-1PGSTY~resolute_all.deb pigsty 2.0.0 13.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-utl-smtp/postgresql-17-utl-smtp_2.0.0-1PGSTY~resolute_all.deb
@ el8.x86_64 16 pg_utl_smtp_16 pg_utl_smtp_16-2.0-2PGDG.rhel8.10.noarch.rpm pgdg 2.0 19.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_utl_smtp_16-2.0-2PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 16 pg_utl_smtp_16 pg_utl_smtp_16-2.0-1PGDG.rhel8.10.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_utl_smtp_16-2.0-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 16 pg_utl_smtp_16 pg_utl_smtp_16-1.0-2PGDG.rhel8.10.noarch.rpm pgdg 1.0 12.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_utl_smtp_16-1.0-2PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 16 pg_utl_smtp_16 pg_utl_smtp_16-2.0-2PGDG.rhel8.10.noarch.rpm pgdg 2.0 19.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_utl_smtp_16-2.0-2PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 16 pg_utl_smtp_16 pg_utl_smtp_16-2.0-1PGDG.rhel8.10.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_utl_smtp_16-2.0-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 16 pg_utl_smtp_16 pg_utl_smtp_16-1.0-2PGDG.rhel8.10.noarch.rpm pgdg 1.0 12.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_utl_smtp_16-1.0-2PGDG.rhel8.10.noarch.rpm
@ el9.x86_64 16 pg_utl_smtp_16 pg_utl_smtp_16-2.0-2PGDG.rhel9.9.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_utl_smtp_16-2.0-2PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 16 pg_utl_smtp_16 pg_utl_smtp_16-2.0-2PGDG.rhel9.8.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_utl_smtp_16-2.0-2PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 16 pg_utl_smtp_16 pg_utl_smtp_16-2.0-2PGDG.rhel9.7.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_utl_smtp_16-2.0-2PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 16 pg_utl_smtp_16 pg_utl_smtp_16-2.0-1PGDG.rhel9.8.noarch.rpm pgdg 2.0 19.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_utl_smtp_16-2.0-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 16 pg_utl_smtp_16 pg_utl_smtp_16-2.0-1PGDG.rhel9.7.noarch.rpm pgdg 2.0 19.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_utl_smtp_16-2.0-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 16 pg_utl_smtp_16 pg_utl_smtp_16-1.0-2PGDG.rhel9.8.noarch.rpm pgdg 1.0 12.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_utl_smtp_16-1.0-2PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 16 pg_utl_smtp_16 pg_utl_smtp_16-1.0-2PGDG.rhel9.7.noarch.rpm pgdg 1.0 12.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_utl_smtp_16-1.0-2PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 16 pg_utl_smtp_16 pg_utl_smtp_16-1.0-2PGDG.rhel9.6.noarch.rpm pgdg 1.0 12.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_utl_smtp_16-1.0-2PGDG.rhel9.6.noarch.rpm
@ el9.aarch64 16 pg_utl_smtp_16 pg_utl_smtp_16-2.0-2PGDG.rhel9.9.noarch.rpm pgdg 2.0 19.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_utl_smtp_16-2.0-2PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 16 pg_utl_smtp_16 pg_utl_smtp_16-2.0-2PGDG.rhel9.8.noarch.rpm pgdg 2.0 19.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_utl_smtp_16-2.0-2PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 16 pg_utl_smtp_16 pg_utl_smtp_16-2.0-2PGDG.rhel9.7.noarch.rpm pgdg 2.0 19.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_utl_smtp_16-2.0-2PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 16 pg_utl_smtp_16 pg_utl_smtp_16-2.0-1PGDG.rhel9.8.noarch.rpm pgdg 2.0 19.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_utl_smtp_16-2.0-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 16 pg_utl_smtp_16 pg_utl_smtp_16-2.0-1PGDG.rhel9.7.noarch.rpm pgdg 2.0 19.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_utl_smtp_16-2.0-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 16 pg_utl_smtp_16 pg_utl_smtp_16-1.0-2PGDG.rhel9.8.noarch.rpm pgdg 1.0 12.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_utl_smtp_16-1.0-2PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 16 pg_utl_smtp_16 pg_utl_smtp_16-1.0-2PGDG.rhel9.7.noarch.rpm pgdg 1.0 12.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_utl_smtp_16-1.0-2PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 16 pg_utl_smtp_16 pg_utl_smtp_16-1.0-2PGDG.rhel9.6.noarch.rpm pgdg 1.0 12.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_utl_smtp_16-1.0-2PGDG.rhel9.6.noarch.rpm
@ el10.x86_64 16 pg_utl_smtp_16 pg_utl_smtp_16-2.0-2PGDG.rhel10.3.noarch.rpm pgdg 2.0 19.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_utl_smtp_16-2.0-2PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 16 pg_utl_smtp_16 pg_utl_smtp_16-2.0-2PGDG.rhel10.2.noarch.rpm pgdg 2.0 19.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_utl_smtp_16-2.0-2PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 16 pg_utl_smtp_16 pg_utl_smtp_16-2.0-2PGDG.rhel10.1.noarch.rpm pgdg 2.0 19.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_utl_smtp_16-2.0-2PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 16 pg_utl_smtp_16 pg_utl_smtp_16-2.0-1PGDG.rhel10.2.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_utl_smtp_16-2.0-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 16 pg_utl_smtp_16 pg_utl_smtp_16-2.0-1PGDG.rhel10.1.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_utl_smtp_16-2.0-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 16 pg_utl_smtp_16 pg_utl_smtp_16-1.0-2PGDG.rhel10.2.noarch.rpm pgdg 1.0 12.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_utl_smtp_16-1.0-2PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 16 pg_utl_smtp_16 pg_utl_smtp_16-1.0-2PGDG.rhel10.1.noarch.rpm pgdg 1.0 12.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_utl_smtp_16-1.0-2PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 16 pg_utl_smtp_16 pg_utl_smtp_16-1.0-2PGDG.rhel10.0.noarch.rpm pgdg 1.0 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_utl_smtp_16-1.0-2PGDG.rhel10.0.noarch.rpm
@ el10.aarch64 16 pg_utl_smtp_16 pg_utl_smtp_16-2.0-2PGDG.rhel10.3.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_utl_smtp_16-2.0-2PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 16 pg_utl_smtp_16 pg_utl_smtp_16-2.0-2PGDG.rhel10.2.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_utl_smtp_16-2.0-2PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 16 pg_utl_smtp_16 pg_utl_smtp_16-2.0-2PGDG.rhel10.1.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_utl_smtp_16-2.0-2PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 16 pg_utl_smtp_16 pg_utl_smtp_16-2.0-1PGDG.rhel10.2.noarch.rpm pgdg 2.0 19.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_utl_smtp_16-2.0-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 16 pg_utl_smtp_16 pg_utl_smtp_16-2.0-1PGDG.rhel10.1.noarch.rpm pgdg 2.0 19.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_utl_smtp_16-2.0-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 16 pg_utl_smtp_16 pg_utl_smtp_16-1.0-2PGDG.rhel10.2.noarch.rpm pgdg 1.0 12.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_utl_smtp_16-1.0-2PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 16 pg_utl_smtp_16 pg_utl_smtp_16-1.0-2PGDG.rhel10.1.noarch.rpm pgdg 1.0 12.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_utl_smtp_16-1.0-2PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 16 pg_utl_smtp_16 pg_utl_smtp_16-1.0-2PGDG.rhel10.0.noarch.rpm pgdg 1.0 12.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_utl_smtp_16-1.0-2PGDG.rhel10.0.noarch.rpm
@ d12.x86_64 16 postgresql-16-utl-smtp postgresql-16-utl-smtp_2.0.0-1PGSTY~bookworm_all.deb pigsty 2.0.0 14.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-utl-smtp/postgresql-16-utl-smtp_2.0.0-1PGSTY~bookworm_all.deb
@ d12.aarch64 16 postgresql-16-utl-smtp postgresql-16-utl-smtp_2.0.0-1PGSTY~bookworm_all.deb pigsty 2.0.0 14.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-utl-smtp/postgresql-16-utl-smtp_2.0.0-1PGSTY~bookworm_all.deb
@ d13.x86_64 16 postgresql-16-utl-smtp postgresql-16-utl-smtp_2.0.0-1PGSTY~trixie_all.deb pigsty 2.0.0 14.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-utl-smtp/postgresql-16-utl-smtp_2.0.0-1PGSTY~trixie_all.deb
@ d13.aarch64 16 postgresql-16-utl-smtp postgresql-16-utl-smtp_2.0.0-1PGSTY~trixie_all.deb pigsty 2.0.0 14.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-utl-smtp/postgresql-16-utl-smtp_2.0.0-1PGSTY~trixie_all.deb
@ u22.x86_64 16 postgresql-16-utl-smtp postgresql-16-utl-smtp_2.0.0-1PGSTY~jammy_all.deb pigsty 2.0.0 13.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-utl-smtp/postgresql-16-utl-smtp_2.0.0-1PGSTY~jammy_all.deb
@ u22.aarch64 16 postgresql-16-utl-smtp postgresql-16-utl-smtp_2.0.0-1PGSTY~jammy_all.deb pigsty 2.0.0 13.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-utl-smtp/postgresql-16-utl-smtp_2.0.0-1PGSTY~jammy_all.deb
@ u24.x86_64 16 postgresql-16-utl-smtp postgresql-16-utl-smtp_2.0.0-1PGSTY~noble_all.deb pigsty 2.0.0 13.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-utl-smtp/postgresql-16-utl-smtp_2.0.0-1PGSTY~noble_all.deb
@ u24.aarch64 16 postgresql-16-utl-smtp postgresql-16-utl-smtp_2.0.0-1PGSTY~noble_all.deb pigsty 2.0.0 13.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-utl-smtp/postgresql-16-utl-smtp_2.0.0-1PGSTY~noble_all.deb
@ u26.x86_64 16 postgresql-16-utl-smtp postgresql-16-utl-smtp_2.0.0-1PGSTY~resolute_all.deb pigsty 2.0.0 13.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-utl-smtp/postgresql-16-utl-smtp_2.0.0-1PGSTY~resolute_all.deb
@ u26.aarch64 16 postgresql-16-utl-smtp postgresql-16-utl-smtp_2.0.0-1PGSTY~resolute_all.deb pigsty 2.0.0 13.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-utl-smtp/postgresql-16-utl-smtp_2.0.0-1PGSTY~resolute_all.deb
@ el8.x86_64 15 pg_utl_smtp_15 pg_utl_smtp_15-2.0-2PGDG.rhel8.10.noarch.rpm pgdg 2.0 19.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_utl_smtp_15-2.0-2PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 15 pg_utl_smtp_15 pg_utl_smtp_15-2.0-1PGDG.rhel8.10.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_utl_smtp_15-2.0-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 15 pg_utl_smtp_15 pg_utl_smtp_15-1.0-2PGDG.rhel8.10.noarch.rpm pgdg 1.0 12.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_utl_smtp_15-1.0-2PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 15 pg_utl_smtp_15 pg_utl_smtp_15-2.0-2PGDG.rhel8.10.noarch.rpm pgdg 2.0 19.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_utl_smtp_15-2.0-2PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 15 pg_utl_smtp_15 pg_utl_smtp_15-2.0-1PGDG.rhel8.10.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_utl_smtp_15-2.0-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 15 pg_utl_smtp_15 pg_utl_smtp_15-1.0-2PGDG.rhel8.10.noarch.rpm pgdg 1.0 12.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_utl_smtp_15-1.0-2PGDG.rhel8.10.noarch.rpm
@ el9.x86_64 15 pg_utl_smtp_15 pg_utl_smtp_15-2.0-2PGDG.rhel9.9.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_utl_smtp_15-2.0-2PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 15 pg_utl_smtp_15 pg_utl_smtp_15-2.0-2PGDG.rhel9.8.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_utl_smtp_15-2.0-2PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 15 pg_utl_smtp_15 pg_utl_smtp_15-2.0-2PGDG.rhel9.7.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_utl_smtp_15-2.0-2PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 15 pg_utl_smtp_15 pg_utl_smtp_15-2.0-1PGDG.rhel9.8.noarch.rpm pgdg 2.0 19.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_utl_smtp_15-2.0-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 15 pg_utl_smtp_15 pg_utl_smtp_15-2.0-1PGDG.rhel9.7.noarch.rpm pgdg 2.0 19.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_utl_smtp_15-2.0-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 15 pg_utl_smtp_15 pg_utl_smtp_15-1.0-2PGDG.rhel9.8.noarch.rpm pgdg 1.0 12.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_utl_smtp_15-1.0-2PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 15 pg_utl_smtp_15 pg_utl_smtp_15-1.0-2PGDG.rhel9.7.noarch.rpm pgdg 1.0 12.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_utl_smtp_15-1.0-2PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 15 pg_utl_smtp_15 pg_utl_smtp_15-1.0-2PGDG.rhel9.6.noarch.rpm pgdg 1.0 12.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_utl_smtp_15-1.0-2PGDG.rhel9.6.noarch.rpm
@ el9.aarch64 15 pg_utl_smtp_15 pg_utl_smtp_15-2.0-2PGDG.rhel9.9.noarch.rpm pgdg 2.0 19.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_utl_smtp_15-2.0-2PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 15 pg_utl_smtp_15 pg_utl_smtp_15-2.0-2PGDG.rhel9.8.noarch.rpm pgdg 2.0 19.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_utl_smtp_15-2.0-2PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 15 pg_utl_smtp_15 pg_utl_smtp_15-2.0-2PGDG.rhel9.7.noarch.rpm pgdg 2.0 19.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_utl_smtp_15-2.0-2PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 15 pg_utl_smtp_15 pg_utl_smtp_15-2.0-1PGDG.rhel9.8.noarch.rpm pgdg 2.0 19.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_utl_smtp_15-2.0-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 15 pg_utl_smtp_15 pg_utl_smtp_15-2.0-1PGDG.rhel9.7.noarch.rpm pgdg 2.0 19.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_utl_smtp_15-2.0-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 15 pg_utl_smtp_15 pg_utl_smtp_15-1.0-2PGDG.rhel9.8.noarch.rpm pgdg 1.0 12.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_utl_smtp_15-1.0-2PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 15 pg_utl_smtp_15 pg_utl_smtp_15-1.0-2PGDG.rhel9.7.noarch.rpm pgdg 1.0 12.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_utl_smtp_15-1.0-2PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 15 pg_utl_smtp_15 pg_utl_smtp_15-1.0-2PGDG.rhel9.6.noarch.rpm pgdg 1.0 12.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_utl_smtp_15-1.0-2PGDG.rhel9.6.noarch.rpm
@ el10.x86_64 15 pg_utl_smtp_15 pg_utl_smtp_15-2.0-2PGDG.rhel10.3.noarch.rpm pgdg 2.0 19.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_utl_smtp_15-2.0-2PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 15 pg_utl_smtp_15 pg_utl_smtp_15-2.0-2PGDG.rhel10.2.noarch.rpm pgdg 2.0 19.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_utl_smtp_15-2.0-2PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 15 pg_utl_smtp_15 pg_utl_smtp_15-2.0-2PGDG.rhel10.1.noarch.rpm pgdg 2.0 19.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_utl_smtp_15-2.0-2PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 15 pg_utl_smtp_15 pg_utl_smtp_15-2.0-1PGDG.rhel10.2.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_utl_smtp_15-2.0-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 15 pg_utl_smtp_15 pg_utl_smtp_15-2.0-1PGDG.rhel10.1.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_utl_smtp_15-2.0-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 15 pg_utl_smtp_15 pg_utl_smtp_15-1.0-2PGDG.rhel10.2.noarch.rpm pgdg 1.0 12.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_utl_smtp_15-1.0-2PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 15 pg_utl_smtp_15 pg_utl_smtp_15-1.0-2PGDG.rhel10.1.noarch.rpm pgdg 1.0 12.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_utl_smtp_15-1.0-2PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 15 pg_utl_smtp_15 pg_utl_smtp_15-1.0-2PGDG.rhel10.0.noarch.rpm pgdg 1.0 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_utl_smtp_15-1.0-2PGDG.rhel10.0.noarch.rpm
@ el10.aarch64 15 pg_utl_smtp_15 pg_utl_smtp_15-2.0-2PGDG.rhel10.3.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_utl_smtp_15-2.0-2PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 15 pg_utl_smtp_15 pg_utl_smtp_15-2.0-2PGDG.rhel10.2.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_utl_smtp_15-2.0-2PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 15 pg_utl_smtp_15 pg_utl_smtp_15-2.0-2PGDG.rhel10.1.noarch.rpm pgdg 2.0 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_utl_smtp_15-2.0-2PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 15 pg_utl_smtp_15 pg_utl_smtp_15-2.0-1PGDG.rhel10.2.noarch.rpm pgdg 2.0 19.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_utl_smtp_15-2.0-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 15 pg_utl_smtp_15 pg_utl_smtp_15-2.0-1PGDG.rhel10.1.noarch.rpm pgdg 2.0 19.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_utl_smtp_15-2.0-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 15 pg_utl_smtp_15 pg_utl_smtp_15-1.0-2PGDG.rhel10.2.noarch.rpm pgdg 1.0 12.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_utl_smtp_15-1.0-2PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 15 pg_utl_smtp_15 pg_utl_smtp_15-1.0-2PGDG.rhel10.1.noarch.rpm pgdg 1.0 12.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_utl_smtp_15-1.0-2PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 15 pg_utl_smtp_15 pg_utl_smtp_15-1.0-2PGDG.rhel10.0.noarch.rpm pgdg 1.0 12.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_utl_smtp_15-1.0-2PGDG.rhel10.0.noarch.rpm
@ d12.x86_64 15 postgresql-15-utl-smtp postgresql-15-utl-smtp_2.0.0-1PGSTY~bookworm_all.deb pigsty 2.0.0 14.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-utl-smtp/postgresql-15-utl-smtp_2.0.0-1PGSTY~bookworm_all.deb
@ d12.aarch64 15 postgresql-15-utl-smtp postgresql-15-utl-smtp_2.0.0-1PGSTY~bookworm_all.deb pigsty 2.0.0 14.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-utl-smtp/postgresql-15-utl-smtp_2.0.0-1PGSTY~bookworm_all.deb
@ d13.x86_64 15 postgresql-15-utl-smtp postgresql-15-utl-smtp_2.0.0-1PGSTY~trixie_all.deb pigsty 2.0.0 14.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-utl-smtp/postgresql-15-utl-smtp_2.0.0-1PGSTY~trixie_all.deb
@ d13.aarch64 15 postgresql-15-utl-smtp postgresql-15-utl-smtp_2.0.0-1PGSTY~trixie_all.deb pigsty 2.0.0 14.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-utl-smtp/postgresql-15-utl-smtp_2.0.0-1PGSTY~trixie_all.deb
@ u22.x86_64 15 postgresql-15-utl-smtp postgresql-15-utl-smtp_2.0.0-1PGSTY~jammy_all.deb pigsty 2.0.0 13.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-utl-smtp/postgresql-15-utl-smtp_2.0.0-1PGSTY~jammy_all.deb
@ u22.aarch64 15 postgresql-15-utl-smtp postgresql-15-utl-smtp_2.0.0-1PGSTY~jammy_all.deb pigsty 2.0.0 13.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-utl-smtp/postgresql-15-utl-smtp_2.0.0-1PGSTY~jammy_all.deb
@ u24.x86_64 15 postgresql-15-utl-smtp postgresql-15-utl-smtp_2.0.0-1PGSTY~noble_all.deb pigsty 2.0.0 13.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-utl-smtp/postgresql-15-utl-smtp_2.0.0-1PGSTY~noble_all.deb
@ u24.aarch64 15 postgresql-15-utl-smtp postgresql-15-utl-smtp_2.0.0-1PGSTY~noble_all.deb pigsty 2.0.0 13.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-utl-smtp/postgresql-15-utl-smtp_2.0.0-1PGSTY~noble_all.deb
@ u26.x86_64 15 postgresql-15-utl-smtp postgresql-15-utl-smtp_2.0.0-1PGSTY~resolute_all.deb pigsty 2.0.0 13.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-utl-smtp/postgresql-15-utl-smtp_2.0.0-1PGSTY~resolute_all.deb
@ u26.aarch64 15 postgresql-15-utl-smtp postgresql-15-utl-smtp_2.0.0-1PGSTY~resolute_all.deb pigsty 2.0.0 13.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-utl-smtp/postgresql-15-utl-smtp_2.0.0-1PGSTY~resolute_all.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pg_utl_smtp` 扩展的 RPM / DEB 包：

```bash
pig build pkg pg_utl_smtp         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pg_utl_smtp` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pg_utl_smtp
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_utl_smtp -v 19  # PG 19
pig ext install -y pg_utl_smtp -v 18  # PG 18
pig ext install -y pg_utl_smtp -v 17  # PG 17
pig ext install -y pg_utl_smtp -v 16  # PG 16
pig ext install -y pg_utl_smtp -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_utl_smtp_19       # PG 19
dnf install -y pg_utl_smtp_18       # PG 18
dnf install -y pg_utl_smtp_17       # PG 17
dnf install -y pg_utl_smtp_16       # PG 16
dnf install -y pg_utl_smtp_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-utl-smtp   # PG 19
apt install -y postgresql-18-utl-smtp   # PG 18
apt install -y postgresql-17-utl-smtp   # PG 17
apt install -y postgresql-16-utl-smtp   # PG 16
apt install -y postgresql-15-utl-smtp   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "pg_utl_smtp" CASCADE;  -- 依赖: plperlu
```

## 用法

来源：

- [官方 README](https://github.com/hexacluster/pg_utl_smtp)
- [v2.0.0 ChangeLog](https://github.com/hexacluster/pg_utl_smtp/blob/main/ChangeLog)
- [扩展控制文件](https://github.com/hexacluster/pg_utl_smtp/blob/main/pg_utl_smtp.control)

`pg_utl_smtp` 2.0.0 通过 `plperlu` 在 PostgreSQL 中提供 Oracle `UTL_SMTP` 兼容能力。2.0 版增加了通过 `utl_smtp.asynchronous`、`utl_smtp.mail_queue` 和 `utl_smtp.async_resend()` 实现的可选异步投递，并改进 SMTP 错误报告和 SSL/TLS 处理。

### 启用

```sql
CREATE EXTENSION plperlu;
CREATE EXTENSION pg_utl_smtp;
```

### 发送邮件

```sql
DO $$
DECLARE
    c utl_smtp.connection;
BEGIN
    c := utl_smtp.open_connection('smtp.example.com', 25);
    CALL utl_smtp.ehlo(c, 'mydomain.com');
    CALL utl_smtp.mail(c, 'sender@example.com');
    CALL utl_smtp.rcpt(c, 'recipient@example.com');
    CALL utl_smtp.open_data(c);
    CALL utl_smtp.write_data(c, 'From: sender@example.com' || E'\r\n');
    CALL utl_smtp.write_data(c, 'To: recipient@example.com' || E'\r\n');
    CALL utl_smtp.write_data(c, 'Subject: Test Email' || E'\r\n');
    CALL utl_smtp.write_data(c, E'\r\n');
    CALL utl_smtp.write_data(c, 'Hello from PostgreSQL!');
    CALL utl_smtp.close_data(c);
    CALL utl_smtp.quit(c);
END;
$$;
```

### 过程

- **OPEN_CONNECTION(host, port, tx_timeout, ...)** - 打开到 SMTP 服务器的连接。返回 `utl_smtp.connection` 类型。通过 `secure_connection_before_smtp` 支持 SSL/TLS。
- **EHLO(c, domain)** / **HELO(c, domain)** - 执行初始 SMTP 握手。
- **MAIL(c, sender)** - 发起邮件事务。
- **RCPT(c, recipient)** - 指定邮件收件人。多个收件人可多次调用。
- **OPEN_DATA(c)** - 发送 DATA 命令开始消息正文。
- **WRITE_DATA(c, data)** - 写入消息正文的一部分。
- **WRITE_RAW_DATA(c, data)** - 向消息正文写入原始数据。
- **CLOSE_DATA(c)** - 关闭数据会话。
- **QUIT(c)** - 终止 SMTP 会话并断开连接。

### 连接类型

```sql
-- utl_smtp.connection 复合类型
(host varchar(255), port integer, tx_timeout integer,
 private_tcp_con integer, private_state integer)
```

### 注意事项

- 需要系统上安装 Perl `Net::SMTP` 模块
- 使用 `E'\r\n'` 作为换行符替代 `utl_tcp.crlf`
- `wallet_path` 和 `wallet_password` 参数未使用
