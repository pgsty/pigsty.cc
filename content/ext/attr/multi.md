---
title: "多扩展包"
linkTitle: "多扩展包"
description: "包含多个扩展的 PostgreSQL 扩展包"
weight: 40
---

以下 **29** 个扩展包中包含多个扩展，共计 **137** 个扩展。

在安装这些包时，您将同时获得包中的所有扩展。主扩展用粗体标出。

## postgis

[`postgis`](/ext/e/postgis) 扩展包共有 **4** 个扩展：

| **ID** | **扩展名** | **版本** | **属性** | **模式** | **描述** |
|:------:|:-----------|:--------:|:--------:|:---------|:---------|
| 1500 | [**`postgis`**](/ext/e/postgis) | `3.7.0` | `-bs-d--` | - | PostGIS 几何和地理空间扩展 |
| 1501 | [`postgis_topology`](/ext/e/postgis_topology) | `3.7.0` | `--s-d--` | `topology` | PostGIS 拓扑空间类型和函数 |
| 1502 | [`postgis_raster`](/ext/e/postgis_raster) | `3.7.0` | `--s-d--` | - | PostGIS 光栅类型和函数 |
| 1503 | [`postgis_sfcgal`](/ext/e/postgis_sfcgal) | `3.7.0` | `--s-d-r` | - | PostGIS SFCGAL 函数 |
{.ext-table .wide .expand}

## address_standardizer

[`address_standardizer`](/ext/e/address_standardizer) 扩展包共有 **2** 个扩展：

| **ID** | **扩展名** | **版本** | **属性** | **模式** | **描述** |
|:------:|:-----------|:--------:|:--------:|:---------|:---------|
| 1505 | [**`address_standardizer`**](/ext/e/address_standardizer) | `3.7` | `--s-d-r` | - | 地址标准化函数。 |
| 1506 | [`address_standardizer_data_us`](/ext/e/address_standardizer_data_us) | `3.7` | `----d-r` | - | 地址标准化函数：美国数据集示例 |
{.ext-table .wide .expand}

## pointcloud

[`pointcloud`](/ext/e/pointcloud) 扩展包共有 **2** 个扩展：

| **ID** | **扩展名** | **版本** | **属性** | **模式** | **描述** |
|:------:|:-----------|:--------:|:--------:|:---------|:---------|
| 1520 | [**`pointcloud`**](/ext/e/pointcloud) | `1.2.5` | `--s-d--` | - | 提供激光雷达点云数据类型支持 |
| 1521 | [`pointcloud_postgis`](/ext/e/pointcloud_postgis) | `1.2.5` | `----dt-` | - | 将激光雷达点云与PostGIS几何类型相集成 |
{.ext-table .wide .expand}

## pg_h3

[`pg_h3`](/ext/e/h3) 扩展包共有 **2** 个扩展：

| **ID** | **扩展名** | **版本** | **属性** | **模式** | **描述** |
|:------:|:-----------|:--------:|:--------:|:---------|:---------|
| 1530 | [**`h3`**](/ext/e/h3) | `4.5.0` | `--s-d-r` | - | H3六边形层级索引支持 |
| 1531 | [`h3_postgis`](/ext/e/h3_postgis) | `4.5.0` | `--s-d-r` | - | H3与PostGIS集成的扩展插件 |
{.ext-table .wide .expand}

## pghydro

[`pghydro`](/ext/e/pghydro) 扩展包共有 **7** 个扩展：

| **ID** | **扩展名** | **版本** | **属性** | **模式** | **描述** |
|:------:|:-----------|:--------:|:--------:|:---------|:---------|
| 1600 | [**`pghydro`**](/ext/e/pghydro) | `6.6` | `----d--` | `pghydro` | PostgreSQL/PostGIS 排水网络分析核心扩展 |
| 1601 | [`pgh_raster`](/ext/e/pgh_raster) | `6.6` | `----d--` | `pgh_raster` | PgHydro 栅格水文分析扩展 |
| 1602 | [`pgh_hgm`](/ext/e/pgh_hgm) | `2.2.6` | `----d--` | `pgh_hgm` | PgHydro 水文地貌分析扩展 |
| 1603 | [`pgh_output`](/ext/e/pgh_output) | `6.6` | `----d--` | `pgh_output` | PgHydro 输出与报表扩展 |
| 1604 | [`pgh_output_en_au`](/ext/e/pgh_output_en_au) | `6.6` | `----d--` | `pgh_output_en_au` | PgHydro 澳式英语输出扩展 |
| 1605 | [`pgh_output_pt_br`](/ext/e/pgh_output_pt_br) | `6.6` | `----d--` | `pgh_output_pt_br` | PgHydro 巴西葡语输出扩展 |
| 1606 | [`pgh_consistency`](/ext/e/pgh_consistency) | `6.6` | `----d--` | `pgh_consistency` | PgHydro Pfafstetter 一致性检查扩展 |
{.ext-table .wide .expand}

## mobilitydb

[`mobilitydb`](/ext/e/mobilitydb) 扩展包共有 **2** 个扩展：

| **ID** | **扩展名** | **版本** | **属性** | **模式** | **描述** |
|:------:|:-----------|:--------:|:--------:|:---------|:---------|
| 1650 | [**`mobilitydb`**](/ext/e/mobilitydb) | `1.3.3` | `--sLd--` | - | MobilityDB 地理空间轨迹数据管理与分析平台 |
| 1651 | [`mobilitydb_datagen`](/ext/e/mobilitydb_datagen) | `1.3.3` | `----d-r` | - | MobilityDB随机数据生成函数 |
{.ext-table .wide .expand}

## qdgc

[`qdgc`](/ext/e/qdgc) 扩展包共有 **2** 个扩展：

| **ID** | **扩展名** | **版本** | **属性** | **模式** | **描述** |
|:------:|:-----------|:--------:|:--------:|:---------|:---------|
| 1700 | [**`qdgc`**](/ext/e/qdgc) | `0.1.0` | `----dtr` | - | 用纯 SQL 编码、解码、遍历和填充扩展四分之一度网格单元（QDGC）编码。 |
| 1710 | [`qdgc_postgis`](/ext/e/qdgc_postgis) | `0.1.0` | `----d-r` | - | 为 QDGC 增加 PostGIS geometry/geography 绑定与区域到网格单元的填充能力。 |
{.ext-table .wide .expand}

## pgroonga

[`pgroonga`](/ext/e/pgroonga) 扩展包共有 **2** 个扩展：

| **ID** | **扩展名** | **版本** | **属性** | **模式** | **描述** |
|:------:|:-----------|:--------:|:--------:|:---------|:---------|
| 2110 | [**`pgroonga`**](/ext/e/pgroonga) | `4.1.1` | `-bs-d--` | - | 使用Groonga，面向所有语言的高速全文检索平台 |
| 2111 | [`pgroonga_database`](/ext/e/pgroonga_database) | `4.1.1` | `--s-d--` | - | 清理损坏的 PGroonga 内部数据库文件的恢复辅助扩展 |
{.ext-table .wide .expand}

## hunspell

[`hunspell`](/ext/e/hunspell_cs_cz) 扩展包共有 **10** 个扩展：

| **ID** | **扩展名** | **版本** | **属性** | **模式** | **描述** |
|:------:|:-----------|:--------:|:--------:|:---------|:---------|
| 2280 | [**`hunspell_cs_cz`**](/ext/e/hunspell_cs_cz) | `1.0` | `----d-r` | - | Hunspell捷克语全文检索词典 |
| 2281 | [`hunspell_de_de`](/ext/e/hunspell_de_de) | `1.0` | `----d-r` | - | Hunspell德语全文检索词典 |
| 2282 | [`hunspell_en_us`](/ext/e/hunspell_en_us) | `1.0` | `----d-r` | - | Hunspell英语全文检索词典 |
| 2283 | [`hunspell_fr`](/ext/e/hunspell_fr) | `1.0` | `----d-r` | - | Hunspell法语全文检索词典 |
| 2284 | [`hunspell_ne_np`](/ext/e/hunspell_ne_np) | `1.0` | `----d-r` | - | Hunspell尼泊尔语全文检索词典 |
| 2285 | [`hunspell_nl_nl`](/ext/e/hunspell_nl_nl) | `1.0` | `----d-r` | - | Hunspell荷兰语全文检索词典 |
| 2286 | [`hunspell_nn_no`](/ext/e/hunspell_nn_no) | `1.0` | `----d-r` | - | Hunspell挪威语全文检索词典 |
| 2287 | [`hunspell_pt_pt`](/ext/e/hunspell_pt_pt) | `1.0` | `----d-r` | - | Hunspell葡萄牙语全文检索词典 |
| 2288 | [`hunspell_ru_ru`](/ext/e/hunspell_ru_ru) | `1.0` | `----d-r` | - | Hunspell俄语全文检索词典 |
| 2289 | [`hunspell_ru_ru_aot`](/ext/e/hunspell_ru_ru_aot) | `1.0` | `----d-r` | - | Hunspell俄语全文检索词典（来自AOT.ru小组） |
{.ext-table .wide .expand}

## citus

[`citus`](/ext/e/citus) 扩展包共有 **2** 个扩展：

| **ID** | **扩展名** | **版本** | **属性** | **模式** | **描述** |
|:------:|:-----------|:--------:|:--------:|:---------|:---------|
| 2400 | [**`citus`**](/ext/e/citus) | `15.0.0` | `--sLd--` | `pg_catalog` | 将 PostgreSQL 横向扩展为分布式数据库 |
| 2401 | [`citus_columnar`](/ext/e/citus_columnar) | `15.0.0` | `--s-d--` | `pg_catalog` | Citus 列式存储引擎 |
{.ext-table .wide .expand}

## pg_lake

[`pg_lake`](/ext/e/pg_lake) 扩展包共有 **9** 个扩展：

| **ID** | **扩展名** | **版本** | **属性** | **模式** | **描述** |
|:------:|:-----------|:--------:|:--------:|:---------|:---------|
| 2560 | [**`pg_lake`**](/ext/e/pg_lake) | `3.7` | `-bsLd--` | `lake` | Snowflake 开源的 PostgreSQL 数据湖与 Iceberg 集成扩展 |
| 2561 | [`pg_extension_base`](/ext/e/pg_extension_base) | `3.7` | `--sLd--` | `extension_base` | Snowflake 提供的 PostgreSQL 扩展开发基础设施，支持库预加载、扩展生命周期后台工作进程和依赖管理 |
| 2562 | [`pg_extension_updater`](/ext/e/pg_extension_updater) | `3.7` | `--sLd--` | `extension_updater` | 在数据库启动时自动执行 ALTER EXTENSION UPDATE 的扩展更新器 |
| 2563 | [`pg_map`](/ext/e/pg_map) | `3.7` | `--s-d--` | `map_type` | pg_lake 内置并依赖的 PostgreSQL Map 数据类型。 |
| 2564 | [`pg_lake_engine`](/ext/e/pg_lake_engine) | `3.7` | `--sLd--` | `__lake__internal__nsp__` | 用于数据湖查询的查询引擎 |
| 2565 | [`pg_lake_iceberg`](/ext/e/pg_lake_iceberg) | `3.7` | `--s-d--` | `lake_iceberg` | PostgreSQL 中的 Iceberg 实现 |
| 2566 | [`pg_lake_table`](/ext/e/pg_lake_table) | `3.7` | `--sLd--` | `__pg_lake_table_writes` | 数据湖表和 Iceberg 表 |
| 2567 | [`pg_lake_copy`](/ext/e/pg_lake_copy) | `3.7` | `--sLd--` | `pg_catalog` | 在 PostgreSQL 与对象存储数据湖文件之间执行 COPY 的扩展 |
| 2569 | [`pg_lake_spatial`](/ext/e/pg_lake_spatial) | `3.7` | `--sLd--` | `pg_catalog` | 通过 PostGIS 与基于 GDAL 的流程为 pg_lake 增加地理空间文件格式和空间函数支持。 |
{.ext-table .wide .expand}

## pg_statecharts

[`pg_statecharts`](/ext/e/pg_statecharts) 扩展包共有 **2** 个扩展：

| **ID** | **扩展名** | **版本** | **属性** | **模式** | **描述** |
|:------:|:-----------|:--------:|:--------:|:---------|:---------|
| 2695 | [**`pg_statecharts`**](/ext/e/pg_statecharts) | `0.2.0` | `----d--` | `fsm` | 层次状态机与事务性事件处理 |
| 2696 | [`pg_statecharts_dev`](/ext/e/pg_statecharts_dev) | `0.2.0` | `----d--` | `fsm` | pg_statecharts 的 SCXML 导入与迁移开发工具 |
{.ext-table .wide .expand}

## pg_lion

[`pg_lion`](/ext/e/pg_lion) 扩展包共有 **3** 个扩展：

| **ID** | **扩展名** | **版本** | **属性** | **模式** | **描述** |
|:------:|:-----------|:--------:|:--------:|:---------|:---------|
| 2715 | [**`pg_lion`**](/ext/e/pg_lion) | `0.3.0` | `--s-d-r` | - | 用于过滤、计数与聚合的 Roaring 位图倒排索引 |
| 2716 | [`pg_lion_citext`](/ext/e/pg_lion_citext) | `0.3.0` | `----d-r` | - | 为 lion 索引提供大小写不敏感的 citext 运算符类 |
| 2717 | [`pg_lion_vector`](/ext/e/pg_lion_vector) | `0.3.0` | `--s-d-r` | - | 为 pgvector 的 vector 与 halfvec 提供带过滤的近邻索引 |
{.ext-table .wide .expand}

## omnigres

[`omnigres`](/ext/e/omni) 扩展包共有 **40** 个扩展：

| **ID** | **扩展名** | **版本** | **属性** | **模式** | **描述** |
|:------:|:-----------|:--------:|:--------:|:---------|:---------|
| 2940 | [**`omni`**](/ext/e/omni) | `0.2.14` | `--sLd--` | `omni` | PostgreSQL即平台，Omnigres主扩展与加载器 |
| 2941 | [`omni_auth`](/ext/e/omni_auth) | `0.1.3` | `----d--` | `omni_auth` | Omnigres 基础会话认证管理模块 |
| 2942 | [`omni_aws`](/ext/e/omni_aws) | `0.1.2` | `----dt-` | `omni_aws` | Omnigres AWS S3 API封装 |
| 2943 | [`omni_cloudevents`](/ext/e/omni_cloudevents) | `0.1.0` | `----dt-` | `omni_cloudevents` | Omnigres CloudEvents 支持 |
| 2944 | [`omni_containers`](/ext/e/omni_containers) | `0.2.0` | `--s-d--` | `omni_containers` | Omnigres Docker容器管理模块 |
| 2945 | [`omni_credentials`](/ext/e/omni_credentials) | `0.2.0` | `----d--` | `omni_credentials` | Omnigres 应用密钥管理模块 |
| 2946 | [`omni_csv`](/ext/e/omni_csv) | `0.1.1` | `--s-d--` | `omni_csv` | Omnigres CSV 工具箱 |
| 2947 | [`omni_datasets`](/ext/e/omni_datasets) | `0.1.0` | `----d--` | `omni_datasets` | Omnigres 数据库置备工具 |
| 2948 | [`omni_email`](/ext/e/omni_email) | `0.1.0` | `----d--` | `omni_email` | Omnigres Email 框架 |
| 2949 | [`omni_http`](/ext/e/omni_http) | `0.1.0` | `----d--` | `omni_http` | Omnigres 基本HTTP类型 |
| 2950 | [`omni_httpc`](/ext/e/omni_httpc) | `0.1.11` | `--s-d--` | `omni_httpc` | Omnigres HTTP客户端 |
| 2951 | [`omni_httpd`](/ext/e/omni_httpd) | `0.4.11` | `--s-d--` | `omni_httpd` | Omnigres HTTP服务器 |
| 2952 | [`omni_id`](/ext/e/omni_id) | `0.4.3` | `--s-d-r` | - | Omnigres ID身份数据类型 |
| 2953 | [`omni_json`](/ext/e/omni_json) | `0.1.1` | `----dt-` | `omni_json` | Omnigres JSON工具箱 |
| 2954 | [`omni_kube`](/ext/e/omni_kube) | `0.4.2` | `--s-d--` | `omni_kube` | Omnigres Kubernetes集成模块 |
| 2955 | [`omni_ledger`](/ext/e/omni_ledger) | `0.1.3` | `--s-d--` | `omni_ledger` | Omnigres 金融账本模块 |
| 2956 | [`omni_manifest`](/ext/e/omni_manifest) | `0.1.2` | `----d--` | `omni_manifest` | Omnigres 包管理清单模块 |
| 2957 | [`omni_mimetypes`](/ext/e/omni_mimetypes) | `0.1.0` | `----d--` | `omni_mimetypes` | Omnigres MIME数据类型 |
| 2958 | [`omni_os`](/ext/e/omni_os) | `0.1.1` | `--s-d--` | `omni_os` | Omnigres 操作系统集成模块 |
| 2959 | [`omni_polyfill`](/ext/e/omni_polyfill) | `0.2.2` | `--s-d--` | `omni_polyfill` | Omnigres Postgres多态API |
| 2960 | [`omni_python`](/ext/e/omni_python) | `0.1.1` | `--s-d--` | `omni_python` | Omnigres 第一类Python支持模块 |
| 2961 | [`omni_regex`](/ext/e/omni_regex) | `0.1.0` | `--s-d-r` | - | Omnigres PCRE兼容正则表达式模块 |
| 2962 | [`omni_rest`](/ext/e/omni_rest) | `0.1.1` | `----d--` | `omni_rest` | Omnigres REST API 工具包 |
| 2963 | [`omni_schema`](/ext/e/omni_schema) | `0.3.0` | `----d--` | `omni_schema` | Omnigres 高级模式管理组件 |
| 2964 | [`omni_seq`](/ext/e/omni_seq) | `0.1.1` | `--s-d--` | `omni_seq` | Omnigres 分布式整型序列号 |
| 2965 | [`omni_service`](/ext/e/omni_service) | `0.1.0` | `----d--` | `omni_service` | Omnigres 服务管理器 |
| 2966 | [`omni_session`](/ext/e/omni_session) | `0.2.0` | `----d--` | `omni_session` | Omnigres 会话管理器 |
| 2967 | [`omni_shmem`](/ext/e/omni_shmem) | `0.1.0` | `--s-d--` | `omni_shmem` | Omnigres 共享内存管理 |
| 2968 | [`omni_sql`](/ext/e/omni_sql) | `0.5.3` | `--s-d--` | `omni_sql` | Omnigres SQL编程组件 |
| 2969 | [`omni_sqlite`](/ext/e/omni_sqlite) | `0.2.2` | `--s-d--` | `omni_sqlite` | Omnigres 嵌入的SQLite支持 |
| 2970 | [`omni_test`](/ext/e/omni_test) | `0.4.0` | `----d--` | `omni_test` | Omnigres 测试框架 |
| 2971 | [`omni_txn`](/ext/e/omni_txn) | `0.5.0` | `--s-d--` | `omni_txn` | Omnigres 事务管理器模块 |
| 2972 | [`omni_types`](/ext/e/omni_types) | `0.3.6` | `--s-d--` | `omni_types` | Omnigres 高级数据类型模块 |
| 2973 | [`omni_var`](/ext/e/omni_var) | `0.3.0` | `--s-d--` | `omni_var` | Omnigres 局部变量模块 |
| 2974 | [`omni_vfs`](/ext/e/omni_vfs) | `0.2.2` | `--s-d--` | `omni_vfs` | Omnigres 虚拟文件系统 |
| 2975 | [`omni_vfs_types_v1`](/ext/e/omni_vfs_types_v1) | `0.1.0` | `----d--` | `omni_vfs_types_v1` | Omnigres 虚拟文件系统（v1） |
| 2976 | [`omni_web`](/ext/e/omni_web) | `0.3.0` | `--s-d--` | `omni_web` | Omnigres Web工具箱 |
| 2977 | [`omni_worker`](/ext/e/omni_worker) | `0.2.1` | `--s-d--` | `omni_worker` | Omnigres 通用Worker池 |
| 2978 | [`omni_xml`](/ext/e/omni_xml) | `0.1.2` | `--s-d--` | `omni_xml` | Omnigres XML工具包 |
| 2979 | [`omni_yaml`](/ext/e/omni_yaml) | `0.1.0` | `--s-d--` | `omni_yaml` | Omnigres YAML工具包 |
{.ext-table .wide .expand}

## pllua

[`pllua`](/ext/e/pllua) 扩展包共有 **4** 个扩展：

| **ID** | **扩展名** | **版本** | **属性** | **模式** | **描述** |
|:------:|:-----------|:--------:|:--------:|:---------|:---------|
| 3020 | [**`pllua`**](/ext/e/pllua) | `2.0` | `--s-d--` | `pg_catalog` | Lua 程序语言 |
| 3021 | [`hstore_pllua`](/ext/e/hstore_pllua) | `1.0` | `--s-d-r` | - | Lua 程序语言的Hstore适配扩展 |
| 3030 | [`plluau`](/ext/e/plluau) | `2.0` | `--s-d--` | `pg_catalog` | Lua 程序语言（不受信任的） |
| 3031 | [`hstore_plluau`](/ext/e/hstore_plluau) | `1.0` | `--s-d-r` | - | Lua 程序语言的Hstore适配扩展（不受信任的） |
{.ext-table .wide .expand}

## plruby

[`plruby`](/ext/e/plruby) 扩展包共有 **4** 个扩展：

| **ID** | **扩展名** | **版本** | **属性** | **模式** | **描述** |
|:------:|:-----------|:--------:|:--------:|:---------|:---------|
| 3160 | [**`plruby`**](/ext/e/plruby) | `2.5` | `--s-d--` | `pg_catalog` | 将 MRI Ruby 嵌入 PostgreSQL，提供非可信过程语言 |
| 3161 | [`jsonb_plruby`](/ext/e/jsonb_plruby) | `1.0` | `--s-d-r` | - | 在 jsonb 与 PL/Ruby 原生 Ruby 数据之间转换 |
| 3162 | [`hstore_plruby`](/ext/e/hstore_plruby) | `1.0` | `--s-d-r` | - | 在 hstore 与 PL/Ruby 的 Ruby Hash 之间转换 |
| 3163 | [`ltree_plruby`](/ext/e/ltree_plruby) | `1.0` | `--s-d-r` | - | 在 ltree 与 PL/Ruby 的 Ruby Array 之间转换 |
{.ext-table .wide .expand}

## pltcl

[`pltcl`](/ext/e/pltcl) 扩展包共有 **2** 个扩展：

| **ID** | **扩展名** | **版本** | **属性** | **模式** | **描述** |
|:------:|:-----------|:--------:|:--------:|:---------|:---------|
| 3240 | [**`pltcl`**](/ext/e/pltcl) | `1.0` | `c-s-dt-` | `pg_catalog` | PL/TCL 存储过程语言 |
| 3250 | [`pltclu`](/ext/e/pltclu) | `1.0` | `c-s-d--` | `pg_catalog` | PL/TCL 存储过程语言（未受信/高权限） |
{.ext-table .wide .expand}

## plperl

[`plperl`](/ext/e/plperl) 扩展包共有 **4** 个扩展：

| **ID** | **扩展名** | **版本** | **属性** | **模式** | **描述** |
|:------:|:-----------|:--------:|:--------:|:---------|:---------|
| 3260 | [**`plperl`**](/ext/e/plperl) | `1.0` | `c-s-dt-` | `pg_catalog` | PL/Perl 存储过程语言 |
| 3261 | [`bool_plperl`](/ext/e/bool_plperl) | `1.0` | `c-s-dtr` | - | 在 bool 和 plperl 之间转换 |
| 3262 | [`hstore_plperl`](/ext/e/hstore_plperl) | `1.0` | `c-s-d-r` | - | 在 hstore 和 plperl 之间转换适配类型 |
| 3263 | [`jsonb_plperl`](/ext/e/jsonb_plperl) | `1.0` | `c-s-dtr` | - | 在 jsonb 和 plperl 之间转换 |
{.ext-table .wide .expand}

## plperlu

[`plperlu`](/ext/e/plperlu) 扩展包共有 **4** 个扩展：

| **ID** | **扩展名** | **版本** | **属性** | **模式** | **描述** |
|:------:|:-----------|:--------:|:--------:|:---------|:---------|
| 3270 | [**`plperlu`**](/ext/e/plperlu) | `1.0` | `c-s-d--` | `pg_catalog` | PL/PerlU 存储过程语言（未受信/高权限） |
| 3271 | [`bool_plperlu`](/ext/e/bool_plperlu) | `1.0` | `c-s-d-r` | - | 在 bool 和 plperlu 之间转换 |
| 3272 | [`jsonb_plperlu`](/ext/e/jsonb_plperlu) | `1.0` | `c-s-d-r` | - | 在 jsonb 和 plperlu 之间转换 |
| 3273 | [`hstore_plperlu`](/ext/e/hstore_plperlu) | `1.0` | `c-s-d-r` | - | 在 hstore 和 plperlu 之间转换适配类型 |
{.ext-table .wide .expand}

## plpython3u

[`plpython3u`](/ext/e/plpython3u) 扩展包共有 **4** 个扩展：

| **ID** | **扩展名** | **版本** | **属性** | **模式** | **描述** |
|:------:|:-----------|:--------:|:--------:|:---------|:---------|
| 3290 | [**`plpython3u`**](/ext/e/plpython3u) | `1.0` | `c-s-d--` | `pg_catalog` | PL/Python3 存储过程语言（未受信/高权限） |
| 3291 | [`jsonb_plpython3u`](/ext/e/jsonb_plpython3u) | `1.0` | `c-s-d-r` | - | 在 jsonb 和 plpython3u 之间转换 |
| 3292 | [`ltree_plpython3u`](/ext/e/ltree_plpython3u) | `1.0` | `c-s-d-r` | - | 在 ltree 和 plpython3u 之间转换 |
| 3293 | [`hstore_plpython3u`](/ext/e/hstore_plpython3u) | `1.0` | `c-s-d-r` | - | 在 hstore 和 plpython3u 之间转换 |
{.ext-table .wide .expand}

## pg_xenophile

[`pg_xenophile`](/ext/e/pg_xenophile) 扩展包共有 **2** 个扩展：

| **ID** | **扩展名** | **版本** | **属性** | **模式** | **描述** |
|:------:|:-----------|:--------:|:--------:|:---------|:---------|
| 3670 | [**`pg_xenophile`**](/ext/e/pg_xenophile) | `0.8.3` | `----d--` | `xeno` | PostgreSQL i8n与l10n工具包 |
| 3671 | [`l10n_table_dependent_extension`](/ext/e/l10n_table_dependent_extension) | `0.8.3` | `----d-r` | - | PostgreSQL l10n 工具包 |
{.ext-table .wide .expand}

## pg_readme

[`pg_readme`](/ext/e/pg_readme) 扩展包共有 **2** 个扩展：

| **ID** | **扩展名** | **版本** | **属性** | **模式** | **描述** |
|:------:|:-----------|:--------:|:--------:|:---------|:---------|
| 4300 | [**`pg_readme`**](/ext/e/pg_readme) | `0.7.1` | `----d-r` | - | 根据 PostgreSQL COMMENT 对象生成 Markdown README |
| 4301 | [`pg_readme_test_extension`](/ext/e/pg_readme_test_extension) | `0.7.1` | `----d-r` | - | 用于测试 pg_readme 文档生成的夹具扩展 |
{.ext-table .wide .expand}

## pgpool

[`pgpool`](/ext/e/pgpool_adm) 扩展包共有 **3** 个扩展：

| **ID** | **扩展名** | **版本** | **属性** | **模式** | **描述** |
|:------:|:-----------|:--------:|:--------:|:---------|:---------|
| 5900 | [**`pgpool_adm`**](/ext/e/pgpool_adm) | `4.7.4` | `--s-d-r` | - | PGPool 管理函数 |
| 5910 | [`pgpool_recovery`](/ext/e/pgpool_recovery) | `4.7.4` | `--s-d-r` | - | PGPool辅助扩展，从v4.3提供的恢复函数 |
| 5920 | [`pgpool_regclass`](/ext/e/pgpool_regclass) | `4.7.4` | `--s-d-r` | - | PGPool辅助扩展，RegClass替代 |
{.ext-table .wide .expand}

## pg_flight_recorder

[`pg_flight_recorder`](/ext/e/pgfr_record) 扩展包共有 **2** 个扩展：

| **ID** | **扩展名** | **版本** | **属性** | **模式** | **描述** |
|:------:|:-----------|:--------:|:--------:|:---------|:---------|
| 6060 | [**`pgfr_record`**](/ext/e/pgfr_record) | `2.32.1` | `----d--` | `pgfr_record` | 基于 pg_cron 的服务端 PostgreSQL 性能飞行记录器 |
| 6061 | [`pgfr_analyze`](/ext/e/pgfr_analyze) | `2.32.1` | `----d--` | `pgfr_analyze` | pgfr_record 采集数据的报告与性能分析函数 |
{.ext-table .wide .expand}

## pgnodemx

[`pgnodemx`](/ext/e/pgnodemx) 扩展包共有 **2** 个扩展：

| **ID** | **扩展名** | **版本** | **属性** | **模式** | **描述** |
|:------:|:-----------|:--------:|:--------:|:---------|:---------|
| 6450 | [**`pgnodemx`**](/ext/e/pgnodemx) | `2.0.1` | `--sLd-r` | - | 使用SQL查询获取操作系统指标 |
| 6460 | [`pg_proctab`](/ext/e/pg_proctab) | `2.0.1` | `----d-r` | - | 通过SQL接口访问操作系统进程表 |
{.ext-table .wide .expand}

## documentdb

[`documentdb`](/ext/e/documentdb) 扩展包共有 **3** 个扩展：

| **ID** | **扩展名** | **版本** | **属性** | **模式** | **描述** |
|:------:|:-----------|:--------:|:--------:|:---------|:---------|
| 9000 | [**`documentdb`**](/ext/e/documentdb) | `1.2` | `--sLd--` | `documentdb_api` | 微软DocumentDB的API层 |
| 9010 | [`documentdb_core`](/ext/e/documentdb_core) | `1.2` | `--sLd--` | `documentdb_core` | 微软DocumentDB的核心API层实现 |
| 9030 | [`documentdb_extended_rum`](/ext/e/documentdb_extended_rum) | `1.2` | `--sLd-r` | `documentdb_extended_rum_catalog` | DocumentDB扩展RUM索引访问方法 |
{.ext-table .wide .expand}

## ivorysql

[`ivorysql`](/ext/e/ivorysql_ora) 扩展包共有 **6** 个扩展：

| **ID** | **扩展名** | **版本** | **属性** | **模式** | **描述** |
|:------:|:-----------|:--------:|:--------:|:---------|:---------|
| 9140 | [**`ivorysql_ora`**](/ext/e/ivorysql_ora) | `1.1` | `--s-d--` | `sys` | Oracle 兼容扩展 |
| 9150 | [`ora_btree_gin`](/ext/e/ora_btree_gin) | `1.0` | `--s-dt-` | `sys` | Oracle 数据类型 GIN 索引支持 |
| 9160 | [`ora_btree_gist`](/ext/e/ora_btree_gist) | `1.0` | `--s-dt-` | `sys` | Oracle 数据类型 GiST 索引支持 |
| 9170 | [`pg_get_functiondef`](/ext/e/pg_get_functiondef) | `1.0` | `--s-dt-` | - | 获取函数定义 |
| 9180 | [`plisql`](/ext/e/plisql) | `1.0` | `--s-dt-` | `pg_catalog` | PL/iSQL 过程语言 |
| 9190 | [`gb18030_2022`](/ext/e/gb18030_2022) | `1.0` | `--s-dt-` | `pg_catalog` | 支持 GB18030-2022 与 UTF-8 编码转换 |
{.ext-table .wide .expand}

## babelfish

[`babelfish`](/ext/e/babelfishpg_common) 扩展包共有 **4** 个扩展：

| **ID** | **扩展名** | **版本** | **属性** | **模式** | **描述** |
|:------:|:-----------|:--------:|:--------:|:---------|:---------|
| 9300 | [**`babelfishpg_common`**](/ext/e/babelfishpg_common) | `7.0.0` | `--s-d-r` | - | SQL Server 数据类型兼容扩展 |
| 9310 | [`babelfishpg_tsql`](/ext/e/babelfishpg_tsql) | `7.0.0` | `--s-d-r` | - | SQL Server SQL语法兼容性扩展 |
| 9320 | [`babelfishpg_tds`](/ext/e/babelfishpg_tds) | `1.0.0` | `--sLd-r` | - | SQL Server TDS线缆协议兼容扩展 |
| 9330 | [`babelfishpg_money`](/ext/e/babelfishpg_money) | `1.1.0` | `--s-d--` | - | SQL Server 货币数据类型兼容扩展 |
{.ext-table .wide .expand}

## pglogical

[`pglogical`](/ext/e/pglogical) 扩展包共有 **2** 个扩展：

| **ID** | **扩展名** | **版本** | **属性** | **模式** | **描述** |
|:------:|:-----------|:--------:|:--------:|:---------|:---------|
| 9500 | [**`pglogical`**](/ext/e/pglogical) | `2.4.8` | `-bsLd--` | `pglogical` | PostgreSQL逻辑复制：三方扩展实现 |
| 9501 | [`pglogical_origin`](/ext/e/pglogical_origin) | `1.0.0` | `--s-d--` | `pglogical_origin` | 用于从 Postgres 9.4 升级时的兼容性虚拟扩展 |
{.ext-table .wide .expand}
