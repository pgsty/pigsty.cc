---
title: "PGDG 仓库"
icon: fas fa-republican
description: PostgreSQL 官方 APT/YUM 仓库
weight: 5410
---

Pigsty PGSQL 仓库旨在与 PostgreSQL [PGDG 官方仓库](https://www.postgresql.org/download/linux/) 配合使用。

PGDG 提供原生 PostgreSQL 内核软件包。两个仓库合用时，可按平台查询 [**{{< param pgext_count >}} 个已打包扩展**](/ext/)。

> PGDG 镜像持续滚动同步，实际状态以各仓库的 `InRelease` 或 `repomd.xml` 元数据为准。


---------

## 快速上手

您可以安装 [**`pig`**](https://pig.pgsty.com/zh/repo/#repo-add) CLI 工具，并使用它添加 pgdg / pigsty 仓库（推荐）：

```bash
pig repo add pgdg                         # 添加 PGDG 仓库
pig repo add pgdg -u                      # 添加 PGDG 仓库，并更新本地缓存
pig repo add pgdg -u --region=default     # 强制使用全球默认区域的仓库（postgresql.org）
pig repo add pgdg -u --region=china       # 使用中国区域源（RPM 首选腾讯云）
pig repo add pgsql -u                     # pgsql = pgdg + pigsty-pgsql (同时添加 Pigsty 与 PGDG 官方仓库)
pig repo reload                             # 刷新 PIG 仓库目录
pig repo add extra -u --region=default      # 启用可选仓库（含 pgdg19-nonfree）
pig repo add -u                           # all = node + pgsql (pgdg + pigsty) + infra，一次性添加所有仓库
```


---------

## 镜像

2025年5月中旬，PGDG 关闭了 rsync/ftp 同步渠道，导致全球几乎所有 PGDG 镜像站失去同步。根据观察，目前只有 YANDEX，XTOM，PIGSTY 提供定期同步。

Pigsty 镜像同步 PGDG 仓库的子集。v4.7 的 `pgsql` 模块在 EL8 提供 PG15–18，在 EL9/10、Debian 12/13 与 Ubuntu 22.04/24.04/26.04 提供 PG15–19。原生 PG19 使用稳定仓库。

> [!NOTE] 2025-11 更新通知：阿里云/清华TUNA 恢复更新
> 目前阿里云/清华 TUNA 镜像站已经恢复 PGDG 仓库的同步。


---------

## 仓库配置

### EL YUM/DNF 仓库

Pigsty 当前的 EL 部署基线为 9.9 和 10.3。PGDG 镜像继续为 9.8 和 10.2 主机同步兼容仓库。

PIG 1.12.1 内置目录发布后才加入 `pgdg19-nonfree`。先运行 `pig repo reload` 刷新目录，再启用 `extra`。该条目适用于 EL9、EL10 的 `x86_64`，提供 `db2_fdw_19`、`oracle_fdw_19` 等 PG19 扩展。截至 12 月 9 日，Pigsty 镜像还没有发布这两个 non-free/19 目录，可用 `--region=default` 访问 PGDG 上游。 [**仓库目录**](https://github.com/pgsty/pig/blob/ca8933590bea462f0d6d5fcc91e1b90b695479dc/cli/repo/assets/repo.yml)

```yaml
- { name: pgdg-common    ,description: 'PostgreSQL Common'  ,module: pgsql   ,releases: [8,9,10] ,arch: [x86_64, aarch64] ,baseurl: { default: 'https://download.postgresql.org/pub/repos/yum/common/redhat/rhel-$releasever-$basearch'      ,china: 'https://mirrors.cloud.tencent.com/postgresql/repos/yum/common/redhat/rhel-$releasever-$basearch https://repo.pigsty.cc/yum/pgdg/common/redhat/rhel-$releasever-$basearch' ,europe: 'https://mirrors.xtom.de/postgresql/repos/yum/common/redhat/rhel-$releasever-$basearch' } ,meta: { priority: 40 ,module_hotfixes: 1 }}
- { name: pgdg15         ,description: 'PostgreSQL 15'      ,module: pgsql   ,releases: [8,9,10] ,arch: [x86_64, aarch64] ,baseurl: { default: 'https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-$releasever-$basearch'          ,china: 'https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-$releasever-$basearch https://repo.pigsty.cc/yum/pgdg/15/redhat/rhel-$releasever-$basearch'         ,europe: 'https://mirrors.xtom.de/postgresql/repos/yum/15/redhat/rhel-$releasever-$basearch' }     ,meta: { priority: 40 ,module_hotfixes: 1 }}
- { name: pgdg16         ,description: 'PostgreSQL 16'      ,module: pgsql   ,releases: [8,9,10] ,arch: [x86_64, aarch64] ,baseurl: { default: 'https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-$releasever-$basearch'          ,china: 'https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-$releasever-$basearch https://repo.pigsty.cc/yum/pgdg/16/redhat/rhel-$releasever-$basearch'         ,europe: 'https://mirrors.xtom.de/postgresql/repos/yum/16/redhat/rhel-$releasever-$basearch' }     ,meta: { priority: 40 ,module_hotfixes: 1 }}
- { name: pgdg17         ,description: 'PostgreSQL 17'      ,module: pgsql   ,releases: [8,9,10] ,arch: [x86_64, aarch64] ,baseurl: { default: 'https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-$releasever-$basearch'          ,china: 'https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-$releasever-$basearch https://repo.pigsty.cc/yum/pgdg/17/redhat/rhel-$releasever-$basearch'         ,europe: 'https://mirrors.xtom.de/postgresql/repos/yum/17/redhat/rhel-$releasever-$basearch' }     ,meta: { priority: 40 ,module_hotfixes: 1 }}
- { name: pgdg18         ,description: 'PostgreSQL 18'      ,module: pgsql   ,releases: [8,9,10] ,arch: [x86_64, aarch64] ,baseurl: { default: 'https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-$releasever-$basearch'          ,china: 'https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-$releasever-$basearch https://repo.pigsty.cc/yum/pgdg/18/redhat/rhel-$releasever-$basearch'         ,europe: 'https://mirrors.xtom.de/postgresql/repos/yum/18/redhat/rhel-$releasever-$basearch' }     ,meta: { priority: 40 ,module_hotfixes: 1 }}
- { name: pgdg19         ,description: 'PostgreSQL 19'      ,module: pgsql   ,releases: [  9,10] ,arch: [x86_64, aarch64] ,baseurl: { default: 'https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-$releasever-$basearch'          ,china: 'https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-$releasever-$basearch https://repo.pigsty.cc/yum/pgdg/19/redhat/rhel-$releasever-$basearch'         ,europe: 'https://mirrors.xtom.de/postgresql/repos/yum/19/redhat/rhel-$releasever-$basearch' }     ,meta: { priority: 40 ,module_hotfixes: 1 }}
- { name: pgdg19-nonfree ,description: 'PostgreSQL 19+'     ,module: extra   ,releases: [  9,10] ,arch: [x86_64         ] ,baseurl: { default: 'https://download.postgresql.org/pub/repos/yum/non-free/19/redhat/rhel-$releasever-$basearch' ,china: 'https://mirrors.cloud.tencent.com/postgresql/repos/yum/non-free/19/redhat/rhel-$releasever-$basearch https://repo.pigsty.cc/yum/pgdg/non-free/19/redhat/rhel-$releasever-$basearch' ,europe: 'https://mirrors.xtom.de/postgresql/repos/yum/non-free/19/redhat/rhel-$releasever-$basearch' } ,meta: { module_hotfixes: 1 ,skip_if_unavailable: 1 }}
```

### Debian / Ubuntu APT 仓库

```yaml
- { name: pgdg           ,description: 'PGDG'               ,module: pgsql   ,releases: [11,12,13,22,24,26] ,arch: [x86_64, aarch64] ,baseurl: { default: 'https://apt.postgresql.org/pub/repos/apt/ ${distro_codename}-pgdg main'            ,china: 'https://mirrors.cloud.tencent.com/postgresql/repos/apt/ ${distro_codename}-pgdg main' }}
```


---------

## APT GPG 密钥

PGDG APT 仓库使用以下 GPG 密钥签名: `B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8` (`ACCC4CF8`)

MD5 校验和为 `f54c5c1aa1329dc26e33b29762faaec4`，详情参考 https://www.postgresql.org/download/linux/debian/

```bash {tab="官方" group="tab1-tab2" value="tab1"}
sudo curl -fsSL https://www.postgresql.org/media/keys/ACCC4CF8.asc -o /usr/share/postgresql-common/pgdg/apt.postgresql.org.asc
. /etc/os-release
sudo sh -c "echo 'deb [signed-by=/usr/share/postgresql-common/pgdg/apt.postgresql.org.asc] https://apt.postgresql.org/pub/repos/apt $VERSION_CODENAME-pgdg main' > /etc/apt/sources.list.d/pgdg.list"
```

```bash {tab="镜像" value="tab2"}
sudo curl -fsSL https://repo.pigsty.cc/apt/pgdg/ACCC4CF8.key -o /usr/share/postgresql-common/pgdg/apt.postgresql.org.asc
. /etc/os-release
sudo sh -c "echo 'deb [signed-by=/usr/share/postgresql-common/pgdg/apt.postgresql.org.asc] https://repo.pigsty.cc/apt/pgdg/ $VERSION_CODENAME-pgdg main' > /etc/apt/sources.list.d/pgdg.list"
```


---------

## YUM GPG 密钥

PGDG YUM 仓库使用 `https://ftp.postgresql.org/pub/repos/yum/keys/` 中的一系列密钥进行签名。请自行按需选取使用。


---------

## 兼容性

| 平台（x86_64、aarch64） | `pgsql` 提供的 PostgreSQL 大版本 |
|:---|:---|
| EL8 | 15–18 |
| EL9/10, Debian 12/13, Ubuntu 22.04/24.04/26.04 | 15–19 |
{.full-width .wide .expand}
