---
title: 参数列表
weight: 3230
description: NODE 模块提供了 11 组共 73 个 CMDB 参数与 1 个角色默认参数（文档收录 74 项）
icon: fa-solid fa-sliders
modules: [NODE]
categories: [参考]
---


[NODE](/docs/node) 模块负责将主机节点调整到期待的目标状态，并将其纳入 Pigsty 的监控系统中。本页按 11 个参数组收录 74 项参数，包含 `files/cmdb.sql` 中登记的 **73 个 NODE CMDB 参数** 以及 1 个角色默认参数 [`node_tuned_profile_dir`](#node_tuned_profile_dir)。



------------------------------


| 参数组                               | 功能说明               |
|:----------------------------------|:-------------------|
| [`NODE_ID`](#node_id)             | NODE_ID 相关参数       |
| [`NODE_DNS`](#node_dns)           | NODE_DNS 相关参数      |
| [`NODE_PACKAGE`](#node_package)   | NODE_PACKAGE 相关参数  |
| [`NODE_TUNE`](#node_tune)         | NODE_TUNE 相关参数     |
| [`NODE_SEC`](#node_sec)           | NODE_SEC 安全相关参数    |
| [`NODE_ADMIN`](#node_admin)       | NODE_ADMIN 相关参数    |
| [`NODE_TIME`](#node_time)         | NODE_TIME 相关参数     |
| [`NODE_VIP`](#node_vip)           | NODE_VIP 相关参数      |
| [`HAPROXY`](#haproxy)             | HAPROXY 相关参数       |
| [`NODE_EXPORTER`](#node_exporter) | NODE_EXPORTER 相关参数 |
| [`VECTOR`](#vector)               | VECTOR 日志收集相关参数    |
{.full-width .wide .expand}


----------------

## 参数概览

[`NODE_ID`](#node_id) 参数组用于定义节点的身份标识参数，包括节点名称、集群名称，以及是否从 PostgreSQL 借用身份。

| 参数                                              |     类型      |   级别    | 说明                            |
|:------------------------------------------------|:-----------:|:-------:|:------------------------------|
| [`nodename`](#nodename)                         |  `string`   |   `I`   | node 实例标识，如缺失则使用主机名，可选        |
| [`node_cluster`](#node_cluster)                 |  `string`   |   `C`   | node 集群标识，如缺失则使用默认值'nodes'，可选 |
| [`nodename_overwrite`](#nodename_overwrite)     |   `bool`    |   `C`   | 用 nodename 覆盖节点的主机名吗？         |
| [`nodename_exchange`](#nodename_exchange)       |   `bool`    |   `C`   | 在剧本主机之间交换 nodename 吗？         |
| [`node_id_from_pg`](#node_id_from_pg)           |   `bool`    |   `C`   | 如果可行，是否借用 postgres 身份作为节点身份？  |
{.full-width}

[`NODE_DNS`](#node_dns) 参数组用于配置节点的 DNS 解析，包括静态 hosts 记录与动态 DNS 服务器。

| 参数                                                  |     类型     |   级别    | 说明                                |
|:----------------------------------------------------|:----------:|:-------:|:----------------------------------|
| [`node_write_etc_hosts`](#node_write_etc_hosts)     |   `bool`   | `G/C/I` | 是否修改目标节点上的 `/etc/hosts`？          |
| [`node_default_etc_hosts`](#node_default_etc_hosts) | `string[]` |   `G`   | /etc/hosts 中的静态 DNS 记录            |
| [`node_etc_hosts`](#node_etc_hosts)                 | `string[]` |   `C`   | /etc/hosts 中的额外静态 DNS 记录          |
| [`node_dns_method`](#node_dns_method)               |   `enum`   |   `C`   | 如何处理现有 DNS 服务器：add,none,overwrite |
| [`node_dns_servers`](#node_dns_servers)             | `string[]` |   `C`   | /etc/resolv.conf 中的动态域名服务器列表      |
| [`node_dns_options`](#node_dns_options)             | `string[]` |   `C`   | /etc/resolv.conf 中的 DNS 解析选项      |
{.full-width}

[`NODE_PACKAGE`](#node_package) 参数组用于配置节点的软件源与软件包安装，以及 uv Python 虚拟环境。

| 参数                                                |     类型     | 级别  | 说明                            |
|:--------------------------------------------------|:----------:|:---:|:------------------------------|
| [`node_repo_modules`](#node_repo_modules)         |  `string`  | `C/A` | 在节点上启用哪些软件源模块？默认为 local       |
| [`node_repo_remove`](#node_repo_remove)           |   `bool`   | `C/A` | 配置节点软件仓库时，删除节点上现有的仓库吗？        |
| [`node_packages`](#node_packages)                 | `string[]` | `C` | 要在当前节点上安装的软件包列表               |
| [`node_default_packages`](#node_default_packages) | `string[]` | `G` | 默认在所有节点上安装的软件包列表              |
| [`node_uv_env`](#node_uv_env)                     |   `path`   | `C` | uv venv 路径，默认 /data/venv，空则跳过 |
| [`node_pip_packages`](#node_pip_packages)         |  `string`  | `C` | 在 uv venv 中安装的 pip 包          |
{.full-width}

[`NODE_TUNE`](#node_tune) 参数组用于配置节点的内核参数、特性开关与性能调优模板。

| 参数                                                |     类型     | 级别  | 说明                                      |
|:--------------------------------------------------|:----------:|:---:|:----------------------------------------|
| [`node_disable_numa`](#node_disable_numa)         |   `bool`   | `C` | 禁用节点 numa，禁用需要重启                        |
| [`node_disable_swap`](#node_disable_swap)         |   `bool`   | `C` | 禁用节点 Swap，谨慎使用                          |
| [`node_static_network`](#node_static_network)     |   `bool`   | `C` | 重启后保留 DNS 解析器设置，即静态网络，默认启用              |
| [`node_disk_prefetch`](#node_disk_prefetch)       |   `bool`   | `C` | 在 HDD 上配置磁盘预取以提高性能                      |
| [`node_kernel_modules`](#node_kernel_modules)     | `string[]` | `C` | 在此节点上启用的内核模块列表                          |
| [`node_hugepage_count`](#node_hugepage_count)     |   `int`    | `C` | 主机节点分配的 2MB 大页数量，优先级比比例更高               |
| [`node_hugepage_ratio`](#node_hugepage_ratio)     |  `float`   | `C` | 主机节点分配的内存大页占总内存比例，0 默认禁用                |
| [`node_overcommit_ratio`](#node_overcommit_ratio) |  `float`   | `C` | 节点内存允许的 OverCommit 超额比率 (50-100)，0 默认禁用 |
| [`node_tune`](#node_tune-1)                         |   `enum`   | `C` | 节点调优配置文件：无，oltp,olap,crit,tiny          |
| [`node_tuned_profile_dir`](#node_tuned_profile_dir) |  `path`  | `C` | tuned 配置文件目录，由发行版映射确定                 |
| [`node_sysctl_params`](#node_sysctl_params)       |   `dict`   | `C` | 额外的 sysctl 配置参数，k:v 格式                  |
{.full-width .wide .expand}

[`NODE_SEC`](#node_sec) 参数组用于配置节点的安全相关选项，包括 SELinux、防火墙等。

| 参数                                                        |    类型    | 级别  | 说明                                         |
|:----------------------------------------------------------|:--------:|:---:|:-------------------------------------------|
| [`node_selinux_mode`](#node_selinux_mode)                 |  `enum`  | `C` | SELinux 模式：disabled, permissive, enforcing |
| [`node_firewall_mode`](#node_firewall_mode)               |  `enum`  | `C` | 防火墙模式：zone（默认启用），off（关闭），none（自管）          |
| [`node_firewall_intranet`](#node_firewall_intranet)       | `cidr[]` | `C` | 内网 CIDR 列表，用于配置防火墙规则                       |
| [`node_firewall_public_port`](#node_firewall_public_port) | `port[]` | `C` | 公网开放端口列表，默认为 [22, 80, 443]                 |
{.full-width .wide}

[`NODE_ADMIN`](#node_admin) 参数组用于配置节点的管理员用户、数据目录与命令别名。

| 参数                                                    |     类型     | 级别  | 说明                                       |
|:------------------------------------------------------|:----------:|:---:|:-----------------------------------------|
| [`node_data`](#node_data)                             |   `path`   | `C` | 节点主数据目录，默认为 `/data`                      |
| [`node_admin_enabled`](#node_admin_enabled)           |   `bool`   | `C` | 在目标节点上创建管理员用户吗？                          |
| [`node_admin_uid`](#node_admin_uid)                   |   `int`    | `C` | 节点管理员用户的 uid 和 gid                       |
| [`node_admin_username`](#node_admin_username)         | `username` | `C` | 节点管理员用户的名称，默认为 `dba`                     |
| [`node_admin_sudo`](#node_admin_sudo)                 |   `enum`   | `C` | 管理员用户的 sudo 权限：nopass, all, limit        |
| [`node_admin_ssh_exchange`](#node_admin_ssh_exchange) |   `bool`   | `C` | 是否在节点之间交换管理员 SSH 公钥                        |
| [`node_admin_pk_current`](#node_admin_pk_current)     |   `bool`   | `C` | 将当前用户的 ssh 公钥添加到管理员的 authorized_keys 中吗？ |
| [`node_admin_pk_list`](#node_admin_pk_list)           | `string[]` | `C` | 要添加到管理员用户的 ssh 公钥                        |
| [`node_aliases`](#node_aliases)                       |   `dict`   | `C/I` | 配置主机上的 Shell Alias 命令，KV 字典              |
{.full-width .wide .expand}

[`NODE_TIME`](#node_time) 参数组用于配置节点的时区、NTP 时间同步与定时任务。

| 参数                                                  |     类型      |   级别    | 说明                            |
|:----------------------------------------------------|:-----------:|:-------:|:------------------------------|
| [`node_timezone`](#node_timezone)                   |  `string`   |   `C`   | 设置主机节点时区，空字符串跳过               |
| [`node_ntp_enabled`](#node_ntp_enabled)             |   `bool`    |   `C`   | 启用 chronyd 时间同步服务吗？           |
| [`node_ntp_servers`](#node_ntp_servers)             | `string[]`  |   `C`   | Chrony 配置中的 NTP 服务器列表 |
| [`node_crontab_overwrite`](#node_crontab_overwrite) |   `bool`    |   `C`   | 写入 /etc/crontab 时，追加写入还是全部覆盖？ |
| [`node_crontab`](#node_crontab)                     | `string[]`  |   `C`   | 在 /etc/crontab 中的 crontab 条目  |
{.full-width}

[`NODE_VIP`](#node_vip) 参数组用于配置节点集群的 L2 VIP，由 keepalived 实现。

| 参数                                        |     类型     |  级别   | 说明                                  |
|:------------------------------------------|:----------:|:-----:|:------------------------------------|
| [`vip_enabled`](#vip_enabled)             |   `bool`   |  `C`  | 在此节点集群上启用 L2 vip 吗？                 |
| [`vip_address`](#vip_address)             |    `ip`    |  `C`  | 节点 vip 地址的 ipv4 格式，启用 vip 时为必要参数    |
| [`vip_vrid`](#vip_vrid)                   |   `int`    |  `C`  | 所需的整数，1-254，在同一 VLAN 中应唯一           |
| [`vip_role`](#vip_role)                   |   `enum`   |  `I`  | 可选，master/backup，默认为 backup         |
| [`vip_preempt`](#vip_preempt)             |   `bool`   | `C/I` | 可选，true/false，默认为 false，启用 vip 抢占   |
| [`vip_interface`](#vip_interface)         |  `string`  | `C/I` | 节点 vip 网络接口监听，默认为 auto              |
| [`vip_dns_suffix`](#vip_dns_suffix)       |  `string`  |  `C`  | 节点 vip DNS 名称后缀，默认为空字符串             |
| [`vip_auth_pass`](#vip_auth_pass)         | `password` |  `C`  | VRRP 认证密码，空则使用 `<cls>-<vrid>` 作为默认值 |
| [`vip_exporter_port`](#vip_exporter_port) |   `port`   |  `C`  | keepalived exporter 监听端口，默认为 9650   |
{.full-width}

[`HAPROXY`](#haproxy) 参数组用于配置节点上的 HAProxy 负载均衡器与服务暴露。

| 参数                                                  |     类型      |   级别    | 说明                            |
|:----------------------------------------------------|:-----------:|:-------:|:------------------------------|
| [`haproxy_enabled`](#haproxy_enabled)               |   `bool`    |   `C`   | 在此节点上启用 haproxy 吗？            |
| [`haproxy_clean`](#haproxy_clean)                   |   `bool`    | `G/C/A` | 清除所有现有的 haproxy 配置吗？          |
| [`haproxy_reload`](#haproxy_reload)                 |   `bool`    |   `A`   | 配置后重新加载 haproxy 吗？            |
| [`haproxy_auth_enabled`](#haproxy_auth_enabled)     |   `bool`    |   `G`   | 保留参数（管理页面始终启用 HTTP 基本认证）     |
| [`haproxy_admin_username`](#haproxy_admin_username) | `username`  |   `G`   | haproxy 管理用户名，默认为 `admin`     |
| [`haproxy_admin_password`](#haproxy_admin_password) | `password`  |   `G`   | haproxy 管理密码，默认为 `pigsty`     |
| [`haproxy_exporter_port`](#haproxy_exporter_port)   |   `port`    |   `C`   | haproxy exporter 的端口，默认为 9101 |
| [`haproxy_client_timeout`](#haproxy_client_timeout) | `interval`  |   `C`   | haproxy 客户端连接超时，默认为 24h       |
| [`haproxy_server_timeout`](#haproxy_server_timeout) | `interval`  |   `C`   | haproxy 服务器端连接超时，默认为 24h      |
| [`haproxy_services`](#haproxy_services)             | `service[]` |   `C`   | 要在节点上对外暴露的 haproxy 服务列表       |
{.full-width .wide .expand}

[`NODE_EXPORTER`](#node_exporter) 参数组用于配置节点监控 Exporter。

| 参数                                                |   类型   | 级别  | 说明                          |
|:--------------------------------------------------|:------:|:---:|:----------------------------|
| [`node_exporter_enabled`](#node_exporter_enabled) | `bool` | `C` | 在此节点上配置 node_exporter 吗？    |
| [`node_exporter_port`](#node_exporter_port)       | `port` | `C` | node exporter 监听端口，默认为 9100 |
| [`node_exporter_options`](#node_exporter_options) | `arg`  | `C` | node_exporter 的额外服务器选项      |
{.full-width}

[`VECTOR`](#vector) 参数组用于配置 Vector 日志收集器。

| 参数                                            |     类型     |  级别   | 说明                           |
|:----------------------------------------------|:----------:|:-----:|:-----------------------------|
| [`vector_enabled`](#vector_enabled)           |   `bool`   |  `C`  | 启用 vector 日志收集器吗？            |
| [`vector_clean`](#vector_clean)               |   `bool`   | `G/A` | 初始化期间清除 vector 数据目录吗？        |
| [`vector_data`](#vector_data)                 |   `path`   |  `C`  | vector 数据目录，默认为 /data/vector |
| [`vector_port`](#vector_port)                 |   `port`   |  `C`  | vector 指标监听端口，默认为 9598       |
| [`vector_read_from`](#vector_read_from)       |   `enum`   |  `C`  | vector 从头还是从尾开始读取日志          |
| [`vector_log_endpoint`](#vector_log_endpoint) | `string[]` |  `C`  | 日志接收端点 URL 列表；`['infra']` 自动发现 infra 的 VictoriaLogs，`[]` 禁用转发 |
{.full-width}


------------------------------

## `NODE_ID`

每个节点都有 **身份参数**，通过在`<cluster>.hosts`与`<cluster>.vars`中的相关参数进行配置。

Pigsty 使用 **IP 地址** 作为 **数据库节点** 的唯一标识，**该 IP 地址必须是数据库实例监听并对外提供服务的 IP 地址**，但不宜使用公网 IP 地址。
尽管如此，用户并不一定非要通过该 IP 地址连接至该数据库。例如，通过 SSH 隧道或跳板机中转的方式间接操作管理目标节点也是可行的。
但在标识数据库节点时，首要 IPv4 地址依然是节点的核心标识符。**这一点非常重要，用户应当在配置时保证这一点**。
IP 地址即配置清单中主机的 `inventory_hostname`，体现为`<cluster>.hosts`对象中的 `key`。

```yaml
node-test:
  hosts:
    10.10.10.11: { nodename: node-test-1 }
    10.10.10.12: { nodename: node-test-2 }
    10.10.10.13: { nodename: node-test-3 }
  vars:
    node_cluster: node-test
```

除此之外，在 Pigsty 监控系统中，节点还有两个重要的身份参数：[`nodename`](#nodename) 与 [`node_cluster`](#node_cluster)，这两者将在监控系统中被用作节点的 **实例标识**（`ins`） 与 **集群标识** （`cls`）。

```yaml
node_load1{cls="pg-meta", ins="pg-meta-1", ip="10.10.10.10", job="node"}
node_load1{cls="pg-test", ins="pg-test-1", ip="10.10.10.11", job="node"}
node_load1{cls="pg-test", ins="pg-test-2", ip="10.10.10.12", job="node"}
node_load1{cls="pg-test", ins="pg-test-3", ip="10.10.10.13", job="node"}
```

在执行默认的 PostgreSQL 部署时，因为 Pigsty 默认采用节点独占 1:1 部署，因此可以通过 [`node_id_from_pg`](#node_id_from_pg) 参数，将数据库实例的身份参数（[`pg_cluster`](/docs/pgsql/param#pg_cluster) 与 [`pg_seq`](/docs/pgsql/param#pg_seq)）借用至节点的 `ins` 与 `cls` 标签上。

|               名称                |    类型    |  层级   | 必要性    | 说明           |
|:-------------------------------:|:--------:|:-----:|--------|--------------|
|      `inventory_hostname`       |   `ip`   | **-** | **必选** | **节点 IP 地址** |
|     [`nodename`](#nodename)     | `string` | **I** | 可选     | **节点名称**     |
| [`node_cluster`](#node_cluster) | `string` | **C** | 可选     | **节点集群名称**   |
{.full-width .wide .expand}


```yaml
#nodename:                # [实例] # 节点实例标识，如缺失则使用现有主机名，可选，无默认值
node_cluster: nodes       # [集群] # 节点集群标识，如缺失则使用默认值'nodes'，可选
nodename_overwrite: true          # 用 nodename 覆盖节点的主机名吗？
nodename_exchange: false          # 在剧本主机之间交换 nodename 吗？
node_id_from_pg: true             # 如果可行，是否借用 postgres 身份作为节点身份？
```




### `nodename`

参数名称： `nodename`， 类型： `string`， 层次：`I`

主机节点的身份参数，如果没有显式设置，则会使用现有的主机 Hostname 作为节点名。本参数虽然是身份参数，但因为有合理默认值，所以是可选项。

如果启用了 [`node_id_from_pg`](#node_id_from_pg) 选项（默认启用），且当前节点定义了 PGSQL 模块（同时存在非空的 `pg_cluster` 与 `pg_seq`），那么 [`nodename`](#nodename) 会被固定派生为 `${pg_cluster}-${pg_seq}`，**即使已显式设置了 `nodename` 也会被覆盖**。若需要在 PGSQL 节点上保留自定义 `nodename`，请将 `node_id_from_pg` 设置为 `false`。如果节点未定义 PGSQL 模块，且未显式指定 `nodename`，则会回退到主机现有的 HOSTNAME。




### `node_cluster`

参数名称： `node_cluster`， 类型： `string`， 层次：`C`

该选项可为节点显式指定一个集群名称，通常在节点集群层次定义才有意义。使用默认空值将直接使用固定值 `nodes` 作为节点集群标识。

默认启用 [`node_id_from_pg`](#node_id_from_pg)。当 `pg_cluster` 非空，且 `node_cluster` 未设置、为空字符串或为默认值 `nodes` 时，节点使用 `pg_cluster` 作为集群标识。其他自定义的 `node_cluster` 值会保留。







### `nodename_overwrite`

参数名称： `nodename_overwrite`， 类型： `bool`， 层次：`C`

是否使用 [`nodename`](#nodename) 覆盖主机名？默认值为 `true`，在这种情况下，如果你设置了一个非空的 [`nodename`](#nodename)，那么它会被用作当前主机的 HOSTNAME。

如果 [`node_id_from_pg`](#node_id_from_pg) 参数为 `true`（默认启用），且节点上定义了 PGSQL 实例（`pg_cluster` 与 `pg_seq` 均非空），Pigsty 会直接使用 `{{ pg_cluster }}-{{ pg_seq }}` 作为 [`nodename`](#nodename)（覆盖显式设置的 `nodename`），并在本参数为 `true` 时写入主机名。如果该节点没有定义 PGSQL 模块，且 `nodename` 为空，则会保留现有主机名不做修改。

因此，如果您将 [`nodename`](#nodename) 留空，并且没有启用 [`node_id_from_pg`](#node_id_from_pg) 参数时，Pigsty 不会对现有主机名进行任何修改。






### `nodename_exchange`

参数名称： `nodename_exchange`， 类型： `bool`， 层次：`C`

是否在剧本节点间交换主机名？默认值为：`false`

启用此参数时，同一批组执行 [**`node.yml`**](/docs/node/playbook#nodeyml) 剧本的节点之间会相互交换节点名称，写入 `/etc/hosts` 中。





### `node_id_from_pg`

参数名称： `node_id_from_pg`， 类型： `bool`， 层次：`C`

从节点上 1:1 部署的 PostgreSQL 实例/集群上借用身份参数？ 默认值为 `true`。

Pigsty 中的 PostgreSQL 实例与节点默认使用 1:1 部署，因此，您可以从数据库实例上“借用” 身份参数。
此参数默认启用，这意味着一套 PostgreSQL 集群如果没有特殊配置，主机节点集群和实例的身份参数默认值是与数据库身份参数保持一致的。对于问题分析，监控数据处理都提供了额外便利。





------------------------------

## `NODE_DNS`

Pigsty 会为节点配置静态 DNS 解析记录与动态 DNS 服务器。

如果您的节点供应商已经为您配置了 DNS 服务器，您可以将 [`node_dns_method`](#node_dns_method) 设置为 `none` 跳过 DNS 设置。

```yaml
node_write_etc_hosts: true        # modify `/etc/hosts` on target node?
node_default_etc_hosts:           # static dns records in `/etc/hosts`
  - "${admin_ip} i.pigsty"
node_etc_hosts: []                # extra static dns records in `/etc/hosts`
node_dns_method: add              # how to handle dns servers: add,none,overwrite
node_dns_servers: ['${admin_ip}'] # dynamic nameserver in `/etc/resolv.conf`
node_dns_options:                 # dns resolv options in `/etc/resolv.conf`
  - options single-request-reopen timeout:1
```




### `node_write_etc_hosts`

参数名称： `node_write_etc_hosts`， 类型： `bool`， 层次：`G/C/I`

是否修改目标节点上的 `/etc/hosts`？默认值为 `true`。例如，在容器环境中通常不允许修改此配置文件，此时可设为 `false` 跳过。




### `node_default_etc_hosts`

参数名称： `node_default_etc_hosts`， 类型： `string[]`， 层次：`G`

默认写入所有节点 `/etc/hosts` 的静态 DNS 记录，默认值为：

```yaml
["${admin_ip} i.pigsty"]
```

[`node_default_etc_hosts`](#node_default_etc_hosts) 是一个数组，每个元素都是一条 DNS 记录，格式为 `<ip> <name>`，您可以指定多个用空格分隔的域名。

这个参数是用于配置全局静态 DNS 解析记录的，如果您希望为单个集群与实例配置特定的静态 DNS 解析，则可以使用 [`node_etc_hosts`](#node_etc_hosts) 参数。






### `node_etc_hosts`

参数名称： `node_etc_hosts`， 类型： `string[]`， 层次：`C`

写入节点 `/etc/hosts` 的额外的静态 DNS 记录，默认值为：`[]` 空数组。

本参数与 [`node_default_etc_hosts`](#node_default_etc_hosts)，形式一样，但用途不同：适合在集群/实例层面进行配置。




### `node_dns_method`

参数名称： `node_dns_method`， 类型： `enum`， 层次：`C`

如何配置 DNS 服务器？有三种选项：`add`、`none`、`overwrite`，默认值为 `add`。

* `add`：将 [`node_dns_servers`](#node_dns_servers) 中的记录写入 `/etc/resolv.conf`，置于已有 DNS 服务器 **之前**，再从 `/etc/resolv.conf` 和 systemd-resolved 的上游列表中去重追加最多三个已有地址，排除 `127.0.0.53`、`127.0.0.54`、管理节点 IP 及已配置的服务器。（默认）
* `overwrite`：使用 [`node_dns_servers`](#node_dns_servers) 中的记录覆盖 `/etc/resolv.conf`
* `none`：跳过 DNS 服务器配置，如果您的环境中已经配置有 DNS 服务器，则可以直接跳过 DNS 配置。




在 `add` 与 `overwrite` 模式下，角色也会从 `/etc/nsswitch.conf` 的 `hosts:` 行移除 `resolve` 项。Debian 13 上的 `pg-meta` 等单标签名称即可经配置的 DNS 服务器解析。

### `node_dns_servers`

参数名称： `node_dns_servers`， 类型： `string[]`， 层次：`C`

配置 `/etc/resolv.conf` 中的动态 DNS 服务器列表：默认值为： `["${admin_ip}"]`，即将管理节点作为首要 DNS 服务器。





### `node_dns_options`

参数名称： `node_dns_options`， 类型： `string[]`， 层次：`C`

`/etc/resolv.conf` 中的 DNS 解析选项，默认值为：

```yaml
- "options single-request-reopen timeout:1"
```

如果 [`node_dns_method`](#node_dns_method) 配置为 `add` 或 `overwrite`，则本配置项中的记录会被首先写入 `/etc/resolv.conf` 中。具体格式请参考 Linux 文档关于 `/etc/resolv.conf` 的说明











------------------------------

## `NODE_PACKAGE`

Pigsty 会为纳入管理的节点配置 Yum 源，并安装软件包，以及配置 uv Python 虚拟环境。

```yaml
node_repo_modules: local          # upstream repo to be added on node, local by default.
node_repo_remove: true            # remove existing repo on node?
node_packages: [openssh-server]   # packages to be installed current nodes with latest version
#node_default_packages:           # default packages to be installed on all nodes
node_uv_env: /data/venv           # uv venv path, /data/venv by default, empty to skip
node_pip_packages: ''             # pip packages to be installed in uv venv
```  




### `node_repo_modules`

参数名称： `node_repo_modules`， 类型： `string`， 层次：`C/A`

需要在节点上添加的软件源模块列表，形式同 [`repo_modules`](/docs/infra/param#repo_modules)。默认值为 `local`，即使用 [`repo_upstream`](/docs/infra/param#repo_upstream) 中 `local` 所指定的本地软件源。

当 Pigsty 纳管节点时，会根据此参数的值来过滤 [`repo_upstream`](/docs/infra/param#repo_upstream) 中的条目，只有 `module` 字段与此参数值匹配的条目才会被添加到节点的软件源中。

Docker CE 官方仓库与 EL 平台的 Nginx 官方仓库已从 `infra` 模块拆分为独立的 `docker` 与 `nginx` 模块。若某业务节点不通过本地仓库（`local`）而直接挂载上游仓库安装 Docker 或新版 Nginx，请按需将其设为 `node,docker` 或 `node,nginx`。






### `node_repo_remove`

参数名称： `node_repo_remove`， 类型： `bool`， 层次：`C/A`

是否移除节点已有的软件仓库定义？默认值为：`true`。

如果启用，则 Pigsty 会 **移除** 节点上 `/etc/yum.repos.d` 中原有的配置文件，并备份至 `/etc/yum.repos.d/backup`。
在 Debian/Ubuntu 系统上，则是 `/etc/apt/sources.list(.d)` 备份至 `/etc/apt/backup`。






### `node_packages`

参数名称： `node_packages`， 类型： `string[]`， 层次：`C`

在当前节点上要安装并升级的软件包列表，默认值为：`[openssh-server]`，即在安装时会将 sshd 升级到最新版本（避免安全漏洞）。

每一个数组元素都是字符串：由逗号分隔的软件包名称。形式上与 [`node_default_packages`](#node_default_packages) 相同。本参数通常用于在节点/集群层面指定需要额外安装的软件包。

在本参数中指定的软件包，会 **升级到可用的最新版本**，如果您需要保持现有节点软件版本不变（存在即可），请使用 [`node_default_packages`](#node_default_packages) 参数。






### `node_default_packages`

参数名称： `node_default_packages`， 类型： `string[]`， 层次：`G`

默认在所有节点上安装的软件包。该参数本身没有单一的跨平台默认值；如果用户未显式设置，`node_id` 角色会根据操作系统版本和 CPU 架构，从
[`roles/node_id/vars`](https://github.com/pgsty/pigsty/tree/main/roles/node_id/vars) 对应的 `<os>.<arch>.yml` 文件中加载 `node_packages_default`。

这是字符串数组类型，每一行都是 **由逗号分隔** 的软件包列表字符串。不同发行版、版本与架构的映射可能不同，不能把某一份 EL 或 Debian 列表视为所有同族系统的通用默认值。

在此变量中指定的软件包，只要求 **存在**，而不要求 **最新**。如果您需要安装最新版本的软件包，请使用 [`node_packages`](#node_packages) 参数。

例如，当前 `EL 9 x86_64` 的平台映射值为：

```yaml
- bash,python3,sudo,acl,ca-certificates,openssl,curl,wget,lz4,zstd,unzip,bzip2,gzip,tar,tzdata,chrony,openssh-server,util-linux,rsync,psmisc,logrotate
- pv,jq,git,make,patch,lsof,less,ncdu,htop,iotop,socat,net-tools,telnet,ipvsadm,tuned,numactl,nvme-cli,sysstat,keepalived,etcd,haproxy,vector,pig,uv,wg
- zlib,readline,xz,glibc-langpack-en,cronie,openssh-clients,node-exporter,bind-utils,iproute,iputils,nmap-ncat,procps-ng,vim-minimal,yum,audit,grubby,chkconfig
```

当前 `Debian 13 x86_64` 的平台映射值为：

```yaml
- bash,python3,sudo,acl,ca-certificates,openssl,curl,wget,lz4,zstd,unzip,bzip2,gzip,tar,tzdata,chrony,openssh-server,util-linux,rsync,psmisc,logrotate
- pv,jq,git,make,patch,lsof,less,ncdu,htop,iotop,socat,net-tools,telnet,ipvsadm,tuned,numactl,nvme-cli,sysstat,keepalived,etcd,haproxy,vector,pig,uv,wg
- zlib1g,libreadline-dev,xz-utils,locales,cron,openssh-client,node-exporter,bind9-dnsutils,iproute2,iputils-ping,netcat-openbsd,procps,vim-tiny
```

本参数形式上与 [`node_packages`](#node_packages) 相同，但通常用于全局层面覆盖平台映射，指定所有节点都必须安装的软件包。




### `node_uv_env`

参数名称： `node_uv_env`， 类型： `path`， 层次：`C`

uv 虚拟环境路径，默认值为：`/data/venv`。设置为空字符串 `''` 则跳过 uv 虚拟环境的配置。

当此参数非空时，Pigsty 会在节点上使用 `uv venv` 命令创建 Python 虚拟环境，并根据 [`node_pip_packages`](#node_pip_packages) 安装指定的 pip 包。

在中国区域（`region: china`）时，会自动配置 `/etc/uv/uv.toml` 使用腾讯云 PyPI 镜像 `https://mirrors.cloud.tencent.com/pypi/simple/` 加速下载。




### `node_pip_packages`

参数名称： `node_pip_packages`， 类型： `string`， 层次：`C`

在 uv 虚拟环境中安装的 pip 包列表，默认值为：空字符串 `''`。

使用空格分隔多个包名，例如：`'ansible pgcli requests pandas'`。

仅当 [`node_uv_env`](#node_uv_env) 非空时此参数才会生效。




------------------------------

## `NODE_TUNE`

主机节点特性、内核模块与参数调优模板。


```yaml
node_disable_numa: false          # disable node numa, reboot required
node_disable_swap: false          # disable node swap, use with caution
node_static_network: true         # preserve dns resolver settings after reboot
node_disk_prefetch: false         # setup disk prefetch on HDD to increase performance
node_kernel_modules: [ softdog, ip_vs, ip_vs_rr, ip_vs_wrr, ip_vs_sh ]
node_hugepage_count: 0            # number of 2MB hugepage, take precedence over ratio
node_hugepage_ratio: 0            # node mem hugepage ratio, 0 disable it by default
node_overcommit_ratio: 0          # node mem overcommit ratio, 0 disable it by default
node_tune: oltp                   # node tuned profile: none,oltp,olap,crit,tiny
node_tuned_profile_dir: /etc/tuned # node tuned profile directory
node_sysctl_params:               # sysctl parameters in k:v format in addition to tuned
  fs.nr_open: 8388608
```





### `node_disable_numa`

参数名称： `node_disable_numa`， 类型： `bool`， 层次：`C`

是否关闭 NUMA？默认不关闭 NUMA：`false`。

注意，关闭 NUMA 需要重启机器后方可生效！如果您不清楚如何绑核，在生产环境使用数据库时建议关闭 NUMA。







### `node_disable_swap`

参数名称： `node_disable_swap`， 类型： `bool`， 层次：`C`

是否关闭 SWAP？ 默认不关闭 SWAP：`false`。

通常情况下不建议关闭 SWAP，例外情况是如果您有足够的内存用于独占式 PostgreSQL 部署，则可以关闭 SWAP 提高性能。

例外：当您的节点用于部署 Kubernetes 模块时，应当禁用 SWAP。






### `node_static_network`

参数名称： `node_static_network`， 类型： `bool`， 层次：`C`

是否使用静态 DNS 服务器，类型：`bool`，层级：C，默认值为：`true`，默认启用。

启用静态网络，意味着您的 DNS Resolv 配置不会因为机器重启与网卡变动被覆盖，建议启用，或由网络工程师负责配置。





### `node_disk_prefetch`

参数名称： `node_disk_prefetch`， 类型： `bool`， 层次：`C`

是否启用磁盘预读？默认不启用：`false`。

针对 HDD 部署的实例可以优化性能，使用机械硬盘时建议启用。





### `node_kernel_modules`

参数名称： `node_kernel_modules`， 类型： `string[]`， 层次：`C`

启用哪些内核模块？默认启用以下内核模块：

```yaml
node_kernel_modules: [ softdog, ip_vs, ip_vs_rr, ip_vs_wrr, ip_vs_sh ]
```

形式上是由内核模块名称组成的数组，声明了需要在节点上安装的内核模块。






### `node_hugepage_count`

参数名称： `node_hugepage_count`， 类型： `int`， 层次：`C`

在节点上分配 2MB 大页的数量，默认为 `0`，另一个相关的参数是 [`node_hugepage_ratio`](#node_hugepage_ratio)。

如果这两个参数 `node_hugepage_count` 和 `node_hugepage_ratio` 都为 `0`（默认），则大页将完全被禁用，本参数的优先级相比 [`node_hugepage_ratio`](#node_hugepage_ratio) 更高，因为它更加精确。

如果设定了一个非零值，它将被写入 `/etc/sysctl.d/hugepage.conf` 中应用生效；负值将不起作用，高于 90% 节点内存的数字将被限制为节点内存的 90%

如果不为零，它应该略大于 [`pg_shared_buffer_ratio`](/docs/pgsql/param#pg_shared_buffer_ratio) 的对应值，这样才能让 PostgreSQL 用上大页。





### `node_hugepage_ratio`

参数名称： `node_hugepage_ratio`， 类型： `float`， 层次：`C`

节点内存大页占内存的比例，默认为 `0`（禁用），有效范围为 `(0, 0.90)`（严格大于 `0` 且小于 `0.90`；超过此范围将回退为 `0`）。PostgreSQL 场景通常建议设置在 `0.25` ～ `0.40` 之间。

此内存比例将以大页的形式分配，并为 PostgreSQL 预留。 [`node_hugepage_count`](#node_hugepage_count) 是具有更高优先级和精度的参数版本。

默认值：`0`，这将设置 `vm.nr_hugepages=0` 并完全不使用大页。

本参数应该等于或略大于 [`pg_shared_buffer_ratio`](/docs/pgsql/param#pg_shared_buffer_ratio)，如果不为零。

例如，如果您为 Postgres 共享缓冲区默认分配了25%的内存，您可以将此值设置为 0.27 ~ 0.30，并在初始化后使用 `/pg/bin/pg-tune-hugepage` 精准回收浪费的大页。





### `node_overcommit_ratio`

参数名称： `node_overcommit_ratio`， 类型： `float`， 层次：`C`

节点内存超额分配比率，默认为：`0`。这是一个从 `0` 到 `100+` 的整数。

默认值：`0`，这将设置 `vm.overcommit_memory=0`，否则将使用 `vm.overcommit_memory=2`， 并使用此值作为 `vm.overcommit_ratio`。

建议在 pgsql 独占节点上设置 `vm.overcommit_ratio`，避免内存过度提交。





### `node_tune`

参数名称： `node_tune`， 类型： `enum`， 层次：`C`

针对机器进行调优的预制方案，基于 `tuned` 提供服务。有五种模式：

* `none`：跳过 `tuned` 调优配置
* `tiny`：微型虚拟机
* `oltp`：常规 OLTP 模板，优化延迟（默认值）
* `olap`：常规 OLAP 模板，优化吞吐量
* `crit`：核心金融业务模板，优化脏页数量

通常，数据库的调优模板 [`pg_conf`](/docs/pgsql/param#pg_conf) 应当与机器调优模板配套。







### `node_tuned_profile_dir`

参数名称：`node_tuned_profile_dir`，类型：`path`，层次：`C`

Pigsty 写入 `tiny`、`oltp`、`olap` 与 `crit` 调优配置的目录。角色默认值为 `/etc/tuned`，随后由平台变量适配发行版目录布局：EL 10、Debian 13 与 Ubuntu 26 使用 `/etc/tuned/profiles`；EL 8/9、Debian 12 与 Ubuntu 22/24 使用 `/etc/tuned`。

通常无需手工覆盖；仅当目标系统的 tuned 配置目录偏离 Pigsty 已知平台映射时才应设置本参数。



### `node_sysctl_params`

参数名称： `node_sysctl_params`， 类型： `dict`， 层次：`C`

使用 K:V 形式的 sysctl 内核参数（通过 Ansible `sysctl` 模块写入并立即生效），作为 `tuned` profile 的补充。

默认值为：

```yaml
node_sysctl_params:
  fs.nr_open: 8388608
```

默认设置 `fs.nr_open=8388608` 用于确保内核每进程 FD 上限不小于 Pigsty systemd unit 中的 `LimitNOFILE=8388608`，避免在部分发行版 / systemd 组合上服务启动时 `setrlimit` 失败。

这是一个 KV 结构的字典参数，Key 是内核 `sysctl` 参数名，Value 是参数值。你也可以考虑直接在 `roles/node/templates` 中的 tuned 模板中直接定义额外的 sysctl 参数。







------------------------------

## `NODE_SEC`

节点安全相关参数，包括 SELinux 与防火墙配置。

```yaml
node_selinux_mode: permissive             # selinux mode: disabled, permissive, enforcing
node_firewall_mode: zone                  # firewall mode: zone (default, enabled), off (disable), none (skip & self-managed)
node_firewall_intranet:           # which intranet cidr considered as internal network
  - 10.0.0.0/8
  - 192.168.0.0/16
  - 172.16.0.0/12
node_firewall_public_port:        # expose these ports to public network in zone mode
  - 22                            # enable ssh access
  - 80                            # enable http access
  - 443                           # enable https access
```




### `node_selinux_mode`

参数名称： `node_selinux_mode`， 类型： `enum`， 层次：`C`

SELinux 运行模式，默认值为：`permissive`（宽容模式）。

可选值：

* `disabled`：完全禁用 SELinux（等同于旧版本的 `node_disable_selinux: true`）
* `permissive`：宽容模式，记录违规但不阻止（推荐，默认值）
* `enforcing`：强制模式，严格执行 SELinux 策略

如果您没有专业的操作系统/安全专家，建议使用 `permissive` 或 `disabled` 模式。

请注意，SELinux 默认只在 EL 系列系统上启用，如果你想要在 Debian/Ubuntu 系统上启用 SELinux，请自行安装并启用 SELinux 配置。
另外，SELinux 模式的更改可能需要重启系统才能完全生效。





### `node_firewall_mode`

参数名称： `node_firewall_mode`， 类型： `enum`， 层次：`C`

防火墙运行模式，默认值为：`zone`（启用防火墙并按分区规则管理）。
自 v4.1 起，默认值从 `none` 调整为 `zone`，即默认启用防火墙。

可选值：

* `zone`：启用防火墙并配置规则：内网信任，公网只开放指定端口（默认值）。
* `off`：关闭并禁用防火墙（等同于旧版本的 `node_disable_firewall: true`）。
* `none`：不修改防火墙状态与规则，由用户完全自管。

在 EL 系统上使用 `firewalld` 服务，在 Debian/Ubuntu 系统上使用 `ufw` 服务。为保证跨发行版行为一致，Pigsty 默认采用 `zone` 模式：自动启用系统防火墙，内网全通，公网仅开放 [`node_firewall_public_port`](#node_firewall_public_port)。

如果您需要完全自行维护防火墙规则（例如仅依赖云安全组，或已有企业级防火墙策略），可以设置为 `none` 跳过 Pigsty 的防火墙管理；若要显式关闭系统防火墙，请使用 `off`。

需要公网暴露的生产环境建议使用 `zone` 模式，配合 [`node_firewall_intranet`](#node_firewall_intranet) 和 [`node_firewall_public_port`](#node_firewall_public_port) 进行精细化访问控制。`zone` 模式会在防火墙未运行时自动启用防火墙。




### `node_firewall_intranet`

参数名称： `node_firewall_intranet`， 类型： `cidr[]`， 层次：`C`

内网 CIDR 地址列表（自 v4.0 版本引入），默认值为：

```yaml
node_firewall_intranet:
  - 10.0.0.0/8
  - 172.16.0.0/12
  - 192.168.0.0/16
```

此参数定义了被视为“内部网络”的 IP 地址范围。来自这些网络的流量将被允许访问所有服务端口，而无需单独配置开放规则。

这些 CIDR 范围内的主机将被视为可信内网主机，享有更宽松的防火墙规则。同时，在 [**PG/PGB HBA 规则**](/docs/concept/sec/auth) 中，这里定义的内网范围也会被视作 “内网” 对待。
由于默认防火墙模式为 `zone`，该列表在默认配置下即生效。





### `node_firewall_public_port`

参数名称： `node_firewall_public_port`， 类型： `port[]`， 层次：`C`

公网开放端口列表，默认值为：`[22, 80, 443]`。

此参数定义了对公网（非内网 CIDR）开放的端口列表。默认开放的端口包括：

* `22`：SSH 服务端口
* `80`：HTTP 服务端口
* `443`：HTTPS 服务端口

您可以根据实际需求调整此列表。例如，如果您需要对外暴露 PostgreSQL，可以显式添加 `5432`：

```yaml
node_firewall_public_port: [22, 80, 443, 5432]
```

Pigsty 中 PostgreSQL 默认安全策略仅允许管理员通过公网访问数据库端口。
如果您想要让其他用户也能通过公网访问数据库，请确保在 PG/PGB HBA 规则中正确配置相应的访问权限。

如果你想要将其他服务端口对公网开放，也可以将它们添加到此列表中。
建议始终保持最小暴露原则，只开放真正需要的服务端口。

请注意，只有当 [`node_firewall_mode`](#node_firewall_mode) 设置为 `zone` 时，此参数才会生效；若设置为 `none` 或 `off` 则不会应用此端口策略。






------------------------------

## `NODE_ADMIN`

这一节关于主机节点上的管理员，谁能登陆，怎么登陆。

```yaml
node_data: /data                  # node main data directory, `/data` by default
node_admin_enabled: true          # create a admin user on target node?
node_admin_uid: 88                # uid and gid for node admin user
node_admin_username: dba          # name of node admin user, `dba` by default
node_admin_sudo: nopass           # admin user's sudo privilege: nopass, all, limit
node_admin_ssh_exchange: false    # exchange admin ssh key among node cluster
node_admin_pk_current: true       # add current user's ssh pk to admin authorized_keys
node_admin_pk_list: []            # ssh public keys to be added to admin user
node_aliases: {}                  # shell aliases to write into `/etc/profile.d/node.alias.sh`
```





### `node_data`

参数名称： `node_data`， 类型： `path`， 层次：`C`

节点的主数据目录，默认为 `/data`。

如果该目录不存在，则该目录会被创建。该目录由 `root:root` 拥有，权限为 `0755`。






### `node_admin_enabled`

参数名称： `node_admin_enabled`， 类型： `bool`， 层次：`C`

是否在本节点上创建一个专用管理员用户？默认值为：`true`。

Pigsty 默认会在每个节点上创建一个管理员用户，默认名为 `dba`（`uid=88`），其 sudo 权限由 [`node_admin_sudo`](#node_admin_sudo) 控制（默认为 `nopass` 免密 sudo）。控制节点上的部署用户通过 [`node_admin_pk_current`](#node_admin_pk_current)（默认 `true`）和 [`node_admin_pk_list`](#node_admin_pk_list) 将公钥单向下发到目标节点以实现 SSH 免密访问；节点间的管理员 SSH 互信由 [`node_admin_ssh_exchange`](#node_admin_ssh_exchange) 单独控制，默认关闭（`false`）。




### `node_admin_uid`

参数名称： `node_admin_uid`， 类型： `int`， 层次：`C`

管理员用户 UID，默认值为：`88`。

请尽可能确保 UID 在所有节点上都相同，可以避免一些无谓的权限问题。

如果默认 UID 88 已经被占用，您可以选择一个其他 UID，手工分配时请注意 UID 命名空间冲突。







### `node_admin_username`

参数名称： `node_admin_username`， 类型： `username`， 层次：`C`

管理员用户名，默认为 `dba`。




### `node_admin_sudo`

参数名称： `node_admin_sudo`， 类型： `enum`， 层次：`C`

管理员用户的 sudo 权限级别，默认值为：`nopass`（免密 sudo）。

可选值：

* `nopass`：授予免密 sudo 权限（默认，允许执行所有命令但无需密码）
* `all`：授予完整 sudo 权限（需要密码）
* `limit`：授予有限的免密 sudo 权限（仅允许执行特定命令：`systemctl`、`journalctl`、`cat`、`less`、`tail`、`head`）

Pigsty 默认使用 `nopass` 模式，管理员用户可以无需密码执行任意 sudo 命令，这对于自动化运维非常方便。

任何未识别的取值都会回退为 `nopass`（`NOPASSWD: ALL`），因此请仅使用上述三个合法值。





### `node_admin_ssh_exchange`

参数名称： `node_admin_ssh_exchange`， 类型： `bool`， 层次：`C`

是否在节点间交换管理员 SSH 公钥，默认为 `false`。

无论是否启用互信，Pigsty 都会为节点管理员 [`node_admin_username`](#node_admin_username) 生成 ECDSA P-384 密钥（`~/.ssh/id_ecdsa`）。重复执行剧本时会复用已有密钥，旧节点上的 `id_rsa` 也会保留。

在本次剧本运行的可达节点中，只有启用此参数的节点参与交换。每个参与节点都将这些节点的管理员公钥加入本机的 `~/.ssh/authorized_keys`，允许管理员在它们之间相互登录。

管理员默认拥有免密 sudo 权限，一个参与节点失陷就可能危及其他参与节点，包括启用了互信的管理节点。控制机通过 [`node_admin_pk_current`](#node_admin_pk_current) 和 [`node_admin_pk_list`](#node_admin_pk_list) 单向下发公钥。若要从备用管理节点执行剧本，可将其公钥加入 `node_admin_pk_list`。关闭互信后，已有密钥和授权会保留。





### `node_admin_pk_current`

参数名称： `node_admin_pk_current`， 类型： `bool`， 层次：`C`

是否将当前节点 & 用户的公钥加入管理员账户，默认值是： `true`

启用时，将会把当前节点上执行此剧本的管理用户的 SSH 公钥（`~/.ssh/id*.pub`）拷贝至目标节点管理员用户的 `authorized_keys` 中。

生产环境部署时，请务必注意此参数，此参数会将当前执行命令用户的默认公钥安装至所有机器的管理用户上。轮换或退役旧密钥时，请同步移走控制端 `~/.ssh/` 下对应的旧 `.pub` 文件，避免后续运行剧本时被重新授权。








### `node_admin_pk_list`

参数名称： `node_admin_pk_list`， 类型： `string[]`， 层次：`C`

可登陆管理员的公钥列表，默认值为：`[]` 空数组。

数组的每一个元素为字符串，内容为写入到管理员用户 `~/.ssh/authorized_keys` 中的公钥，持有对应私钥的用户可以以管理员身份登录。

生产环境部署时，请务必注意此参数，仅将信任的密钥加入此列表中。




### `node_aliases`

参数名称： `node_aliases`， 类型： `dict`， 层次：`C/I`

用于写入主机 `/etc/profile.d/node.alias.sh` 的 shell 别名，默认值为：`{}` 空字典。

此参数允许您为主机的 shell 环境配置方便使用的 alias，此处定义的 K:V 字典将以 `alias k=v` 的形式写入到目标节点的 `profile.d` 文件中生效。

例如，以下命令声明了一个名为 `dp` 的别名，用于快速执行 `docker compose pull` 命令：

```yaml
node_aliases:
  dp: 'docker compose pull'
```







------------------------------

## `NODE_TIME`

关于主机时间/时区/NTP/定时任务的相关配置。

时间同步对于数据库服务来说非常重要，请确保系统 `chronyd` 授时服务正常运行。

```yaml
node_timezone: ''                 # 设置节点时区，空字符串表示跳过
node_ntp_enabled: true            # 启用chronyd时间同步服务？
node_ntp_servers:                 # Chrony 配置中的 NTP 服务器
  - pool pool.ntp.org iburst
node_crontab_overwrite: true      # 覆盖还是追加到`/etc/crontab`？
node_crontab: [ ]                 # `/etc/crontab`中的crontab条目
```


### `node_timezone`

参数名称： `node_timezone`， 类型： `string`， 层次：`C`

设置节点时区，空字符串表示跳过。默认值是空字符串，默认不会修改默认的时区（即使用通常的默认值 UTC）

在中国地区使用时，建议设置为 `Asia/Hong_Kong` / `Asia/Shanghai`。




### `node_ntp_enabled`

参数名称： `node_ntp_enabled`， 类型： `bool`， 层次：`C`

启用 chronyd 时间同步服务？默认值为：`true`

此时 Pigsty 将使用 [`node_ntp_servers`](#node_ntp_servers) 中指定的 NTP 服务器列表覆盖节点的 Chrony 配置：EL 使用 `/etc/chrony.conf`，Debian / Ubuntu 使用 `/etc/chrony/chrony.conf`。

如果您的节点已经配置好了 NTP 服务器，那么可以将此参数设置为 `false` 跳过时间同步配置。




### `node_ntp_servers`

参数名称： `node_ntp_servers`， 类型： `string[]`， 层次：`C`

在 Chrony 配置中使用的 NTP 服务器列表，EL 的路径为 `/etc/chrony.conf`，Debian / Ubuntu 为 `/etc/chrony/chrony.conf`。默认值为：`["pool pool.ntp.org iburst"]`

本参数是一个数组，每一个数组元素是一个字符串，代表一行 NTP 服务器配置。仅当 [`node_ntp_enabled`](#node_ntp_enabled) 启用时生效。

Pigsty 默认使用全球 NTP 服务器 `pool.ntp.org`，您可以根据自己的网络环境修改此参数，例如 `cn.pool.ntp.org iburst`，或内网的时钟服务。

您也可以在配置中使用 `${admin_ip}` 占位符，使用管理节点上的时间服务器。

```yaml
node_ntp_servers: [ 'pool ${admin_ip} iburst' ]
```





### `node_crontab_overwrite`

参数名称： `node_crontab_overwrite`， 类型： `bool`， 层次：`C`

处理 [`node_crontab`](#node_crontab) 中的定时任务时，是追加还是覆盖？默认值为：`true`，即覆盖。

如果您希望在节点上追加定时任务，可以将此参数设置为 `false`，Pigsty 将会在节点的 crontab 上 **追加**，而非 **覆盖所有** 定时任务。






### `node_crontab`

参数名称： `node_crontab`， 类型： `string[]`， 层次：`C`

定义在节点 `/etc/crontab` 中的定时任务：默认值为：`[]` 空数组。

每一个数组元素都是一个字符串，代表一行定时任务。使用标准的系统 crontab 格式：`分 时 日 月 周 用户 命令`。

```yaml
node_crontab:
  - '00 03 * * * root /usr/bin/some-system-task'
```

> **注意**：对于 PostgreSQL 备份等 postgres 用户的定时任务，请使用 [`pg_crontab`](/docs/pgsql/param#pg_crontab) 参数，
> 而非 `node_crontab`。因为 `node_crontab` 在 NODE 初始化阶段写入 `/etc/crontab`，此时 `postgres` 用户可能尚未创建，
> 会导致 cron 报错 `bad username` 并忽略整个 crontab 文件。

当 [`node_crontab_overwrite`](#node_crontab_overwrite) 为 `true`（默认）时，移除节点时会恢复默认的 `/etc/crontab`。




------------------------------

## `NODE_VIP`

您可以为节点集群绑定一个可选的 L2 VIP，默认不启用此特性。L2 VIP 只对一组节点集群有意义，该 VIP 会根据配置的优先级在集群中的节点之间进行切换，确保节点服务的高可用。

请注意，L2 VIP  **只能** 在同一 L2 网段中使用，这可能会对您的网络拓扑产生额外的限制，如果不想受此限制，您可以考虑使用 DNS LB 或者 Haproxy 实现类似的功能。

当启用此功能时，您需要为这个 L2 VIP 显式分配可用的 [`vip_address`](#vip_address) 与 [`vip_vrid`](#vip_vrid)，用户应当确保这两者在同一网段内唯一。

请注意，NODE VIP 与 PG VIP 不同，PG VIP 是为 PostgreSQL 实例服务的 VIP，由 vip-manager 组件管理并绑定在 PG 集群主库上。
而 NODE VIP 由 Keepalived 组件管理，绑定在节点集群上。可以是主备模式，也可以是负载均衡模式，两者可以并存。


```yaml
vip_enabled: false                # enable vip on this node cluster?
# vip_address:         [IDENTITY] # node vip address in ipv4 format, required if vip is enabled
# vip_vrid:            [IDENTITY] # required, integer, 1-254, should be unique among same VLAN
vip_role: backup                  # optional, `master/backup`, backup by default, use as init role
vip_preempt: false                # optional, `true/false`, false by default, enable vip preemption
vip_interface: auto               # node vip network interface to listen, `auto` by default
vip_dns_suffix: ''                # node vip dns name suffix, empty string by default
vip_auth_pass: ''                 # vrrp auth password, empty to use `<cls>-<vrid>` as default
vip_exporter_port: 9650           # keepalived exporter listen port, 9650 by default
```




### `vip_enabled`

参数名称： `vip_enabled`， 类型： `bool`， 层次：`C`

是否在当前这个节点集群中配置一个由 Keepalived 管理的 L2 VIP？ 默认值为： `false`。







### `vip_address`

参数名称： `vip_address`， 类型： `ip`， 层次：`C`

节点 VIP 地址，IPv4 格式（不带 CIDR 网段后缀），当节点启用 [`vip_enabled`](#vip_enabled) 时，这是一个必选参数。

本参数没有默认值，这意味着您必须显式地为节点集群分配一个唯一的 VIP 地址。




### `vip_vrid`

参数名称： `vip_vrid`， 类型： `int`， 层次：`C`

VRID 是一个范围从 `1` 到 `254` 的正整数，用于标识一个网络中的 VIP，当节点启用 [`vip_enabled`](#vip_enabled) 时，这是一个必选参数。

本参数没有默认值，这意味着您必须显式地为节点集群分配一个网段内唯一的 ID。







### `vip_role`

参数名称： `vip_role`， 类型： `enum`， 层次：`I`

节点 VIP 角色，可选值为： `master` 或 `backup`，默认值为 `backup`

该参数的值会被设置为 keepalived 的初始状态。




### `vip_preempt`

参数名称： `vip_preempt`， 类型： `bool`， 层次：`C/I`

是否启用 VIP 抢占？可选参数，默认值为 `false`，即不抢占 VIP。

所谓抢占，是指一个 `backup` 角色的节点，当其优先级高于当前存活且正常工作的 `master` 角色的节点时，是否取抢占其 VIP？






### `vip_interface`

参数名称： `vip_interface`， 类型： `string`， 层次：`C/I`

节点 VIP 监听使用的网卡，默认为 `auto`。Pigsty 会根据 inventory 中的节点 IP 自动探测对应网卡。

您应当使用与节点主 IP 地址（即：你填入清单中 IP 地址）所使用网卡相同的名称。

自动探测不适用于非标准路由、策略路由等特殊网络环境时，可以在实例/节点层次显式覆盖网卡名称。




### `vip_dns_suffix`

参数名称： `vip_dns_suffix`， 类型： `string`， 层次：`C`

节点集群 L2 VIP 使用的 DNS 名称，默认是空字符串，即直接使用集群名本身作为 DNS 名。




### `vip_auth_pass`

参数名称： `vip_auth_pass`， 类型： `password`， 层次：`C`

VRRP 认证密码，用于 keepalived VRRP 协议认证。默认为空字符串。

当为空时，Pigsty 会自动使用 `<cluster_name>-<vrid>` 模式生成密码。
在有安全要求的生产环境中，建议设置一个显式的强密码。




### `vip_exporter_port`

参数名称： `vip_exporter_port`， 类型： `port`， 层次：`C`

keepalived exporter 监听端口号，默认为：`9650`。






------------------------------

## `HAPROXY`

HAProxy 默认在所有节点上安装启用，并以类似于 Kubernetes NodePort 的方式对外暴露服务。

[`PGSQL`](/docs/pgsql) 模块对外 [服务](/docs/pgsql/service/) 使用到了 Haproxy。


```yaml
haproxy_enabled: true             # 在此节点上启用haproxy？
haproxy_clean: false              # 清理所有现有的haproxy配置？
haproxy_reload: true              # 配置后重新加载haproxy？
haproxy_auth_enabled: true        # 保留参数（stats 管理页面始终启用 HTTP 基本认证）
haproxy_admin_username: admin     # haproxy管理用户名，默认为`admin`
haproxy_admin_password: pigsty    # haproxy管理密码，默认为`pigsty`
haproxy_exporter_port: 9101       # haproxy管理/导出端口，默认为9101
haproxy_client_timeout: 24h       # 客户端连接超时，默认为24小时
haproxy_server_timeout: 24h       # 服务器端连接超时，默认为24小时
haproxy_services: []              # 需要在节点上暴露的haproxy服务列表
```



### `haproxy_enabled`

参数名称： `haproxy_enabled`， 类型： `bool`， 层次：`C`

在此节点上启用 haproxy？默认值为： `true`。





### `haproxy_clean`

参数名称： `haproxy_clean`， 类型： `bool`， 层次：`G/C/A`

清理所有现有的 haproxy 配置？默认值为 `false`。




### `haproxy_reload`

参数名称： `haproxy_reload`， 类型： `bool`， 层次：`A`

配置后重新加载 haproxy？默认值为 `true`，配置更改后会重新加载 haproxy。

如果您希望在应用配置前进行手工检查，您可以使用命令参数关闭此选项，并进行检查后再应用。




### `haproxy_auth_enabled`

参数名称： `haproxy_auth_enabled`， 类型： `bool`， 层次：`G`

保留参数，默认值为 `true`。在当前实现中，HAProxy stats 管理页面（`/etc/haproxy/haproxy.cfg`）**始终启用** HTTP 基本认证，将其设为 `false` 不会关闭认证。

如需调整登录凭据，请修改 [`haproxy_admin_username`](#haproxy_admin_username) 与 [`haproxy_admin_password`](#haproxy_admin_password)。




### `haproxy_admin_username`

参数名称： `haproxy_admin_username`， 类型： `username`， 层次：`G`

haproxy 管理员用户名，默认为：`admin`。






### `haproxy_admin_password`

参数名称： `haproxy_admin_password`， 类型： `password`， 层次：`G`

haproxy 管理密码，默认为 `pigsty`

> 在生产环境中请务必修改此密码！




### `haproxy_exporter_port`

参数名称： `haproxy_exporter_port`， 类型： `port`， 层次：`C`

haproxy 流量管理/指标对外暴露的端口，默认为：`9101`







### `haproxy_client_timeout`

参数名称： `haproxy_client_timeout`， 类型： `interval`， 层次：`C`

客户端连接超时，默认为 `24h`。

设置一个超时可以避免难以清理的超长的连接，但如果您真的需要一个长连接，您可以将其设置为更长的时间。







### `haproxy_server_timeout`

参数名称： `haproxy_server_timeout`， 类型： `interval`， 层次：`C`

服务端连接超时，默认为 `24h`。

设置一个超时可以避免难以清理的超长的连接，但如果您真的需要一个长连接，您可以将其设置为更长的时间。





### `haproxy_services`

参数名称： `haproxy_services`， 类型： `service[]`， 层次：`C`

需要在此节点上通过 Haproxy 对外暴露的服务列表，默认值为： `[]` 空数组。

每一个数组元素都是一个服务定义，下面是一个服务定义的例子：

```yaml
haproxy_services:                   # list of haproxy service

  # expose pg-test read only replicas
  - name: pg-test-ro                # [REQUIRED] service name, unique
    port: 5440                      # [REQUIRED] service port, unique
    ip: "*"                         # [OPTIONAL] service listen addr, "*" by default
    protocol: tcp                   # [OPTIONAL] service protocol, 'tcp' by default
    balance: leastconn              # [OPTIONAL] load balance algorithm, roundrobin by default (or leastconn)
    maxconn: 20000                  # [OPTIONAL] max allowed front-end connection, 10000 by default
    default: 'inter 3s fastinter 1s downinter 5s rise 3 fall 3 on-marked-down shutdown-sessions slowstart 30s maxconn 3000 maxqueue 128 weight 100'
    options:
      - option httpchk
      - option http-keep-alive
      - http-check send meth OPTIONS uri /read-only
      - http-check expect status 200
    servers:
      - { name: pg-test-1 ,ip: 10.10.10.11 , port: 5432 , options: check port 8008 , backup: true }
      - { name: pg-test-2 ,ip: 10.10.10.12 , port: 5432 , options: check port 8008 }
      - { name: pg-test-3 ,ip: 10.10.10.13 , port: 5432 , options: check port 8008 }

```

每个服务定义会被渲染为 `/etc/haproxy/conf.d/<service.name>.cfg` 配置文件，并在 HAProxy 重载后生效；主配置固定为 `/etc/haproxy/haproxy.cfg`。

Pigsty 将 HAProxy 单元写入 `/etc/systemd/system/haproxy.service`。可选的环境文件为 `/etc/default/haproxy`，其中仅识别 `EXTRAOPTS`；不要在这里重复传入 `-f`，否则会与单元中固定的主配置和配置目录冲突。若覆盖 `EXTRAOPTS`，请保留默认的 `-S /run/haproxy-master.sock`，以免破坏无缝重载；修改后需要重启服务才能生效。









------------------------------

## `NODE_EXPORTER`

```yaml
node_exporter_enabled: true       # setup node_exporter on this node?
node_exporter_port: 9100          # node exporter listen port, 9100 by default
node_exporter_options: '--no-collector.softnet --no-collector.nvme --collector.tcpstat --collector.processes'
```



### `node_exporter_enabled`

参数名称： `node_exporter_enabled`， 类型： `bool`， 层次：`C`

在当前节点上启用节点指标收集器？默认启用：`true`




### `node_exporter_port`

参数名称： `node_exporter_port`， 类型： `port`， 层次：`C`

对外暴露节点指标使用的端口，默认为 `9100`。





### `node_exporter_options`

参数名称： `node_exporter_options`， 类型： `arg`， 层次：`C`

节点指标采集器的命令行参数，默认值为：

`--no-collector.softnet --no-collector.nvme --collector.tcpstat --collector.processes`

该选项会启用/禁用一些指标收集器，请根据您的需要进行调整。无论此参数如何设置，Pigsty 在部署 `node_exporter` 时都会自动创建 `/var/lib/node_exporter/textfile`（权限 `0755`），并在实际启动命令行末尾固定追加 `--collector.textfile.directory=/var/lib/node_exporter/textfile`，供本机脚本输出自定义 `.prom` 指标文件。






------------------------------

## `VECTOR`

Vector 是 Pigsty 自 v4 起使用的日志收集组件，会收集各个模块产生的日志并发送至基础设施节点上的 VictoriaLogs 服务。

* `INFRA`：基础设施组件的日志只会在 Infra 节点上收集。
    * `nginx-access`：`/var/log/nginx/*.log`（访问日志采集会排除 `error.log`）
    * `nginx-error`：`/var/log/nginx/error.log`，同时兼容旧路径 `/var/log/nginx-error.log`

* `NODES`：主机相关日志，所有节点上都会启用收集。
    * 通过 `journald` 统一采集系统服务日志（`job=syslog`），不依赖固定的 `/var/log/*` 文件路径。

* `PGSQL`：PostgreSQL 相关的日志，只有节点配置了 [PGSQL](/docs/pgsql) 模块才会启用收集。
    * `postgres`：`/pg/log/postgres/*.csv`
    * `patroni`：`/pg/log/patroni/patroni.log`（`job=patroni`）
    * `pgbackrest`：`/pg/log/pgbackrest/*.log`

* `REDIS`：Redis 相关日志，只有节点配置了 [REDIS](/docs/redis) 模块才会启用收集。
    * `redis`：`/var/log/redis/*.log`

> 日志目录会根据这些参数的配置自动调整：[`pg_log_dir`](/docs/pgsql/param#pg_log_dir)、[`patroni_log_dir`](/docs/pgsql/param#patroni_log_dir)、[`pgbackrest_log_dir`](/docs/pgsql/param#pgbackrest_log_dir)。


```yaml
vector_enabled: true              # 启用 vector 日志收集器吗？
vector_clean: false               # 初始化时清除 vector 数据目录吗？
vector_data: /data/vector         # vector 数据目录，默认为 /data/vector
vector_port: 9598                 # vector 指标端口，默认为 9598
vector_read_from: beginning       # vector 从头还是从尾开始读取日志
vector_log_endpoint: [ infra ]    # 日志发送目标端点，默认发送至 infra 组
```



### `vector_enabled`

参数名称： `vector_enabled`， 类型： `bool`， 层次：`C`

是否启用 Vector 日志收集服务？默认值为： `true`

Vector 是 Pigsty 自 v4 起使用的日志收集代理，替代了之前版本使用的 Promtail，用于收集节点和服务的日志并发送至 VictoriaLogs。




### `vector_clean`

参数名称： `vector_clean`， 类型： `bool`， 层次：`G/A`

安装时是否先清理 Vector。默认 `false`，保留现有数据和配置。

设为 `true` 后，`node_monitor` 先停止 Vector，再删除 [`vector_data`](#vector_data) 和 **整个 `/etc/vector` 目录**。这会丢失本地缓冲区和读取位置，部分日志可能被重复采集。节点任务只恢复基础配置和节点日志。若还采集 PostgreSQL、Redis 或 INFRA 日志，需重新注册相应的日志源。

> [!CAUTION] 节点移除
> [`node-rm.yml`](/docs/node/playbook/#node-rmyml) 的 `vector` 任务会停止服务并直接删除 `vector_data`，不检查 `vector_clean`。移除节点前请确认缓冲区已发送完毕，或已保存需要保留的数据。


### `vector_data`

参数名称： `vector_data`， 类型： `path`， 层次：`C`

Vector 数据目录路径，默认值为：`/data/vector`。

Vector 会将日志读取的偏移量和缓冲数据存储在此目录中。





### `vector_port`

参数名称： `vector_port`， 类型： `port`， 层次：`C`

Vector 指标监听端口号，默认为：`9598`

此端口用于暴露 Vector 自身的监控指标，可被 VictoriaMetrics 抓取。




### `vector_read_from`

参数名称： `vector_read_from`， 类型： `enum`， 层次：`C`

Vector 日志读取起始位置，默认值为：`beginning`。

可选值为 `beginning`（从头开始）或 `end`（从尾开始）。`beginning` 会读取现有日志文件的全部内容，`end` 只读取新产生的日志。




### `vector_log_endpoint`

参数名称： `vector_log_endpoint`， 类型： `string[]`， 层次：`C`

日志接收端点列表，默认值为 `[ 'infra' ]`。支持三种配置形式：

* **`['infra']`**（默认值，单元素哨兵值）：自动发现 `infra` 清单组中所有启用了 `vlogs_enabled: true` 的节点，并将日志发送至 `http://<host>:<vlogs_port>/insert/jsonline`。
* **显式 HTTP 接收端 URL 列表**：例如 `['http://10.10.10.10:9428/insert/jsonline']`（支持 `${admin_ip}` 占位符替换）；注意此处填写的是字面 HTTP URL，**不会** 按 Ansible 清单组名解析其他组。
* **`[]`**（空列表）：禁用日志转发（不生成 HTTP sink，Vector 仍继续暴露本地监控指标）。
