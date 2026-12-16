---
title: DNF 变更日志
weight: 5461
description: PostgreSQL 和扩展 RPM 包变更日志和发布说明
icon: fa-brands fa-redhat
categories: [参考]
---

## 2026-12-16

新增 [**`pg_pinecone` 0.15.0**](/ext/e/pg_pinecone/)，支持 PostgreSQL 17–19。请先启用 `vector` 扩展。

## 2026-12-15

- `pg_ducklake` 1.1.0 新增 PG19 支持。建议与 `pg_duckdb` 分实例运行。
- `pg_lake` 软件包升至 3.7.5，SQL 版本仍为 3.7。请同步更新 `pgduck_server` 和独立的 `pg_lake_spatial` 包。
- `fsm_core` 1.4.2 包含从 1.4.1 升级的 SQL 脚本。RPM 同步更新了 PL/JS 1.0.7、pgq_node 3.5.1 和 PGroonga 4.1.1-2。

## 2026-12-14

Mimus 19.0.2-10 修复了 Babelfish 建索引和 `pg_dump` 选择性导出问题，配套包使用同版 SDK 重建。同期更新 `pg_duckdb` 1.2.3、`pg_fts` 1.18.7 和 `pg_mooncake` 0.3.5。

[**完整软件包变更记录**](https://github.com/pgsty/pgext/blob/v1.11.2/db/changelog.csv)

## 2026-12-09

| 名称                 |   旧版本    |     新版本     | 备注                                                                     |
| :------------------- | :---------: | :------------: | :----------------------------------------------------------------------- |
| babelfish-17         |   5.7.0-1   |    5.7.0-2     | PG17.11，EL9/10                                                          |
| babelfish-18         |   6.2.0-2   |    6.2.0-3     | PG18.6，EL9/10                                                           |
| babelfish-19         |      -      | 7.0.0~alpha1-1 | PG19.0，PGSTY 移植预览版，EL9/10                                         |
| edtf_postgres        |    2.0.0    |     2.0.1      | PG15–19，EL8 的 PG15–18 从 1.3.2 升级                                    |
| ivorysql-15          |      -      |     2.3-1      | PG15.3，含 PL/iSQL 和 orafce 3.18，EL9/10                                |
| ivorysql-16          |      -      |     3.4-1      | PG16.4，EL9/10                                                           |
| ivorysql-17          |      -      |     4.6-1      | PG17.6，EL9/10                                                           |
| ivorysql-18          |    5.6-1    |     5.6-2      | PG18.6，EL9/10                                                           |
| ivorysql-18-contrib  |    5.6-3    |     5.6-4      | 内含 pgvector 1.0.0，EL8 包修订 2 → 3                                    |
| ivorysql-19          |    6.0-1    |     6.0-2      | PG19.0，EL9/10                                                           |
| jsquery              |      -      |     1.2-1      | EL9/10 新增 PG19，上游提交 f43eabd                                       |
| mimus-19             |      -      |    19.0.1-1    | PG19.0，EL9/10                                                           |
| mimus-19-contrib     |      -      |    19.0.1-1    | PG19.0 配套模块，EL9/10                                                  |
| mimus-19-devel       |      -      |    19.0.1-1    | PG19.0 头文件与 SDK，EL9/10                                              |
| mimus-19-vector      |      -      |    1.0.0-1     | Mimus 19 首个独立 pgvector 包，EL9/10                                    |
| mobilitydb           |    1.3.2    |     1.3.3      | PG15–19（EL8 最高 PG18），mobilitydb_datagen 缺少 1.3.2 → 1.3.3 升级 SQL |
| openhalodb-19        |  19.0.0-1   |    19.0.0-2    | PG19.0，EL9/10                                                           |
| orioledb-16          |  1.10.3-1   |    1.10.3-2    | PG16.15，EL9/10                                                          |
| orioledb-17          |  1.10.3-1   |    1.10.3-2    | PG17.11，EL9/10                                                          |
| orioledb-18          |  1.10.3-1   |    1.10.3-2    | PG18.6，EL9/10                                                           |
| pg_agent_gate        |    0.4.4    |     0.4.5      | PG18–19（EL8 最高 PG18）                                                 |
| pg_ash               |     1.2     |      2.0       | SQL 扩展名为 `ash`，改为 noarch 包                                       |
| pg_cardano           |    1.2.1    |     1.2.3      | PG15–19（EL8 最高 PG18）                                                 |
| pg_failover_slots    |      -      |    1.2.1-2     | EL9/10 新增 PG19，PR 68 适配复制槽 API                                   |
| pg_fts               |   1.18.5    |     1.18.6     | PG17–19（EL8 最高 PG18）                                                 |
| pg_grammar_guard     |   0.4.10    |     0.5.0      | PG15–19（EL8 最高 PG18）                                                 |
| pg_living_assertions |   0.5.11    |     0.5.12     | PG15–19（EL8 最高 PG18）                                                 |
| pg_local_cache       |    3.1.0    |     3.1.1      | PG15–19（EL8 最高 PG18）                                                 |
| pg_plan_guard        |   1.1.12    |     1.2.0      | PG19                                                                     |
| pg_promise_guard     |   0.2.11    |     0.2.12     | PG15–19（EL8 最高 PG18）                                                 |
| pg_search            |   0.27.1    |     0.28.0     | EL9/10 新增 PG19，EL8 从 0.26.6 升级                                     |
| pg_tre               |    4.6.6    |     4.6.7      | PG17–19（EL8 最高 PG18）                                                 |
| pg_turbovec          |   2.17.0    |     2.17.1     | PG15–19（EL8 最高 PG18）                                                 |
| pgedge-19            |      -      |     19.0-1     | PG19.0，pgEdge 5.0.15，EL9/10                                            |
| pgtde-18             |   18.7-1    |     18.7-3     | Percona 18.7.1，EL8 仍为 18.6，包修订 1 → 2                              |
| pgtde-18-contrib     |   18.7-1    |     18.7-3     | 内含 pgvector 1.0.0，EL8 仍为 18.6，包修订 1 → 2                         |
| pgtde-19             |   19.0-1    |     19.0-3     | PG19.0，Percona 19.0.1，EL9/10                                           |
| pgtde-19-contrib     |   19.0-1    |     19.0-3     | Percona 19.0.1，内含 pgvector 1.0.0，EL9/10                              |
| pllua                |      -      |    2.0.12-1    | EL9/10 新增 PG19，含 plluau 和两项 hstore 转换                           |
| plprofiler           |      -      |    4.2.5-1     | EL9/10 新增 PG19，含上游共享内存修复                                     |
| polardb-17           | 17.12.1.0-1 |  17.12.1.0-2   | PG17.12，EL9/10                                                          |
| redis_fdw            |    2.0.0    |     3.0.0      | SQL 2.1，EL8 从 2.0 快照升级                                             |
| valkey               |    9.2.1    |     9.2.2      | EL9 aarch64 服务包，valkey-devel 覆盖 EL9 双架构                         |
{.wide .expand}

## 2026-12-05

| 名称                | 旧版本 | 新版本 | 备注                                                                                                              |
| :------------------ | :----: | :----: | :---------------------------------------------------------------------------------------------------------------- |
| citus               | 14.3.0 | 15.0.0 | PG15 13.5.0 → 13.6.0，PG16 14.3.0 → 14.4.1，PG17–19 15.0.0。citus 和 citus_columnar 缺少 14.3-1 → 15.0-1 升级 SQL |
| fsm_core            | 1.2.0  | 1.4.0  | PG15–19（EL8 最高 PG18），改用 AGPL-3.0-only，支持从 1.2.0 原位升级                                               |
| groonga             | 16.1.5 | 16.1.8 | 配套 Arrow 25.0.1 和 MeCab                                                                                        |
| haproxy             | 3.4.8  | 3.4.9  | 修复 HTTP/3 崩溃和 HTTP/2 连接泄漏，OpenSSL 兼容构建须在 `global` 配置 `limited-quic` 才能开启 QUIC               |
| ivorysql-18-contrib |  5.6   |  5.6   | 内嵌 PGroonga 4.0.9 使用 Groonga 16.1.8 重建，EL8 包修订 2，EL9/10 包修订 3                                       |
| ivorysql-19         |   -    |  6.0   | PG19.0 内核和私有 libpq 安装至 /usr/ivory-19，PG18 保留 5.6                                                       |
| pg_anon             | 3.3.2  | 3.4.0  | PG15–19（EL8 最高 PG18），按上游 3.4 升级指南重建 anon                                                            |
| pg_cardano          | 1.2.0  | 1.2.1  | PG15–19（EL8 最高 PG18），支持原位 SQL 升级                                                                       |
| pg_fts              | 1.18.1 | 1.18.5 | PG17–19（EL8 最高 PG18），从 1.18.1 起的四段 SQL 升级保留索引                                                     |
| pg_lake             | 3.7.3  | 3.7.4  | EL9/10，PG16–19，含八个扩展和 pgduck_server，可读 3.7.3 的 Parquet 文件                                           |
| pg_nanotime         | 0.3.0  | 0.4.0  | PG17–19（EL8 最高 PG18），升级保留纳秒精度                                                                        |
| pg_pinyin           | 0.0.9  | 0.0.10 | pgrx 0.20.1，最低 PG 版本为 15.20、16.16、17.12、18.7、19.0                                                       |
| pg_stat_ch          | 0.4.2  | 0.4.3  | EL9/10，PG16–19，SQL 0.4，修复错误事件采集和队列锁崩溃                                                            |
| pg_strict           | 1.0.5  | 1.1.0  | PG15–19（EL8 最高 PG18），缺少从 1.0.5 升级的 SQL                                                                 |
| pg_turbovec         | 2.16.4 | 2.17.0 | PG15–19（EL8 最高 PG18），支持索引过滤列，从 2.16.4 升级保留索引                                                  |
| pgroonga            | 4.1.0  | 4.1.0  | 使用 Groonga 16.1.8 重建，EL9 包修订 5，EL8/10 包修订 3                                                           |
| pgx_ulid            | 0.2.3  | 0.3.1  | PG15–19（EL8 最高 PG18），0.3.1 补齐从 0.2.3 和 0.3.0 升级的 SQL                                                  |
| pldebugger          |  1.10  |  1.11  | 补齐 PG19，PG15–18 由 PGDG 提供                                                                                   |
| pljs                | 1.0.5  | 1.0.6  | PG15–19（EL8 最高 PG18），修复 QuickJS 的 Unicode 规范化                                                          |
| provsql             | 1.14.0 | 1.14.1 | PG15–19（EL8 最高 PG18），依赖 uuid-ossp                                                                          |
| timescaledb         | 2.32.1 | 2.32.2 | TSL 最低要求 PG16.16、17.12 或 18.7，PG15 保留 2.28.3                                                             |
| timescaledb_toolkit | 1.29.0 | 1.30.0 | PG16–19（EL8 最高 PG18），支持从 1.29.0 原位升级                                                                  |
{.wide .expand}

## 2026-11-28

| 名称                 |    旧版本    |    新版本    | 备注                                                                              |
| :------------------- | :----------: | :----------: | :-------------------------------------------------------------------------------- |
| babelfish-18         | 6.2.0-1PGSTY | 6.2.0-2PGSTY | TDS 支持 PG18 默认 TLS 组，EL8 重启前须从 `ssl_tls13_ciphers` 移除 TLS 1.2 套件   |
| duckdb_fdw_14        |      -       |      -       | EL9/10 因缺少依赖下架                                                             |
| iban                 |      -       |    1.2.0     | PG15–18，支持校验和验证的 IBAN 类型                                               |
| ivorysql-18-contrib  |  5.6-1PGSTY  |  5.6-2PGSTY  | PostGIS raster 链接 GDAL 3.13                                                     |
| jev                  |    0.2.1     |    0.2.1     | 补齐 EL8、EL9、EL10 双架构 PG18 软件包                                            |
| pg_agent_gate        |    0.4.3     |    0.4.4     | PG18–19                                                                           |
| pg_grammar_guard     |    0.4.9     |    0.4.10    | PG15–19                                                                           |
| pg_lake              |    3.7.1     |    3.7.3     | PG16–19                                                                           |
| pg_later             |    0.4.0     |    0.5.0     | PG15–19。EL9/10 的 PG13 包因缺少依赖下架                                          |
| pg_living_assertions |    0.5.10    |    0.5.11    | PG15–19                                                                           |
| pg_parquet           |    0.6.1     |    0.6.2     | PG15–19                                                                           |
| pg_plan_guard        |      -       |    1.1.12    | PG19，通过 pg_plan_advice 监测查询计划漂移                                        |
| pg_promise_guard     |      -       |    0.2.11    | PG15–19，检查数据库约束及声明的保证                                               |
| pg_render            |    0.1.3     |    0.1.4     | PG15–19                                                                           |
| pg_schedoc_13        |      -       |      -       | EL9/10 因缺少依赖下架                                                             |
| pg_strom             |  6.1-1PGSTY  |  6.1-2PGSTY  | PG15–18，EL9/10 x86_64，依赖 CUDA 13.1 和 Arrow 23。EL10 的 PG14 包因缺少依赖下架 |
| pg_tzf               |    0.3.1     |    0.4.0     | PG15–19                                                                           |
| pg_uint128           |    1.3.0     |    1.4.0     | PG15–19                                                                           |
| pg_variables         |      -       | 1.2.5-2PGSTY | 新增 PG19                                                                         |
| pgbson               | 2.2.0-1PGSTY | 2.2.0-2PGSTY | PG15–18，EL9 使用 libbson 1，EL10 使用 libbson 2。EL10 的 PG14 包因缺少依赖下架   |
| pgedge-17            | 17.12-2PGSTY | 17.12-3PGSTY | 兼容 lolor_17、snowflake_17、spock_17 包名                                        |
| pgelog               | 1.0.2-1PGSTY | 1.0.2-2PGSTY | 使用 pg_variables_19 重建 PG19 noarch 包                                          |
| pgq_node             |      -       |     3.5      | PG15–19，依赖相同 PG 主版本的 PGDG pgq 包                                         |
| pgs3                 |    0.1.1     |    0.1.2     | PG17–19                                                                           |
| postcode             |      -       |    2.1.1     | PG15–19，英国邮编类型，支持索引和前缀查询                                         |
| preprepare           |     0.9      |     0.10     | PG15–19，EL9/10                                                                   |
| rdkit                |   202609.2   |   202609.3   | PG15–18。EL9/10 的 PG14 包因缺少依赖下架                                          |
| timescaledb_toolkit  |    1.28.0    |    1.29.0    | PG16–19                                                                           |
| valkey               |    9.2.0     |    9.2.1     | 独立服务                                                                          |
{.wide .expand}

## 2026-11-25 {.update date="2026-11-25"}

11 月 12–25 日的清点采用 11 月 10 日和 25 日两批签名索引。6 个 YUM 平台按包名和客户端架构计数，新增 1,282 项，撤出 5,461 项，其中 5,457 项是旧的独立 llvmjit 子包。已有候选包中，版本排序升高 2,065 项、降低 3,076 项，另有 1,672 项版本相同而摘要改变。排序降低的候选中，有 2,796 项仅将修订标识从 PIGSTY 改为 PGSTY。

`vchord_bm25` 和 `pg_tokenizer` 在 EL8 的 PG15–18 从 1.1.0 升至 1.3.0，在 EL9/10 的 PG15–19 从 1.2.0 升至 1.3.0。两个包均只声明 PG 大版本依赖。`vchord` 1.5.0 覆盖 EL9/10 的 PG15–19，SQL 升级经 1.4.0。

PGDG 表示主供方，补包指 Pigsty 填补 PGDG 缺口。仅标 pgrx 0.20.1 的条目覆盖 PG15–19。

| 名称                      |             旧版本             |     新版本     | 说明                                |
| :------------------------ | :----------------------------: | :------------: | :---------------------------------- |
| acdat                     |             0.1.1              |     0.1.1      | +PG19                               |
| address_standardizer      |             3.7.0              |     3.7.0      | +PG19，PGDG                         |
| addressing_dictionary     |              1.1               |      1.1       | +PG19                               |
| age                       |            1.8.0-1             |    1.8.0-2     | PG18，位码并入主包                  |
| aggs_for_arrays           |             1.3.3              |     1.3.3      | +PG19                               |
| aggs_for_vecs             |             1.4.1              |     1.4.1      | PG19 numeric 运算                   |
| argm                      |             1.1.1              |     1.1.1      | +PG19                               |
| asn1oid                   |             1.6-2              |     1.6-3      | +PG19，位码并入主包                 |
| aws_s3                    |             0.0.1              |     0.0.1      | +PG19                               |
| block_copy_command        |            0.1.5-1             |    0.1.5-4     | pgrx 0.20.1                         |
| cat_tools                 |             0.4.0              |     0.4.0      | +PG19                               |
| cgal54                    |             5.4.2              |     5.4.2      | 停用 EL8 配方目标                   |
| chkpass                   |              1.0               |      1.0       | +PG19                               |
| citus                     |             14.3.0             |     14.3.0     | PG16–18，同版包摘要变化             |
| codesystem                |             0.2.1              |     0.2.1      | PG19 C11 编译                       |
| colnames                  |             1.7.1              |     1.7.1      | +PG19                               |
| column_encrypt            |              4.0               |      4.0       | +PG19                               |
| containerd.io             |            2.4.2-3             |    2.4.2-4     |                                     |
| count_distinct            |             3.0.2              |     3.0.2      | +PG19，PGDG                         |
| credcheck                 |              6.0               |      6.0       | +PG19，PGDG                         |
| cri-dockerd               |             0.3.14             |     0.3.26     | x86_64，更新 EL8，新增 EL9          |
| cron_utils                |             0.1.0              |     0.1.0      | +PG19                               |
| cryptint                  |             1.0.0              |     1.0.0      | +PG19                               |
| data_historization        |             1.1.0              |     1.1.0      | +PG19                               |
| datasketches              |             1.7.0              |     1.7.0      | +PG19，C++14 编译                   |
| db2fce                    |             0.0.17             |     0.0.17     | +PG19                               |
| db_migrator               |             1.0.0              |     1.0.0      | +PG19                               |
| dbt2                      |             0.62.0             |     0.62.0     | PG17–19 配方，EL 由 PGDG 供包       |
| ddl_historization         |             1.0.0              |     1.0.0      | +PG19                               |
| ddlx                      |              0.31              |      0.32      | +PG19，DDL 排除内部触发器           |
| ddsketch                  |             1.0.1              |     1.0.1      | +PG19                               |
| decoder_raw               |              1.0               |      1.0       | +PG19                               |
| decoderbufs               |             3.7.0              |     3.7.1      | PG19 需登记逻辑解码插件             |
| docker-buildx-plugin      |             0.38.1             |     0.39.1     |                                     |
| docker-ce                 |             29.9.2             |     29.9.3     |                                     |
| docker-ce-cli             |             29.9.2             |     29.9.3     |                                     |
| docker-ce-rootless-extras |             29.9.2             |     29.9.3     |                                     |
| docker-compose-plugin     |             5.7.0              |     5.7.2      |                                     |
| documentdb                |              1.0               |      1.2       | PG16–19，PG15 仅扩展                |
| duckdb_fdw                |            2.0.2-1             |    2.0.2-2     | PG15–19，随 DuckDB 2.0.1 重建       |
| edtf_postgres             |             1.3.2              |     1.3.5      | pgrx 0.20.1                         |
| emaj                      |             5.0.1              |     5.0.1      | +PG19，PGDG                         |
| encsearch                 |            0.1.1-1             |    0.1.1-2     | pgrx 0.20.1                         |
| etcd_fdw                  |             0.0.1              |     0.0.1      | pgrx 0.20.1                         |
| external_file             |              1.2               |      1.2       | +PG19                               |
| fbsql                     |             0.1.0              |     0.1.0      | PG16–19                             |
| firebird_fdw              |             1.4.2              |     1.4.2      | +PG19                               |
| first_last_agg            |             0.1.4              |     0.1.4      | +PG19                               |
| floatfile                 |             1.3.1              |     1.3.1      | +PG19                               |
| floatvec                  |             1.1.1              |     1.1.1      | +PG19                               |
| fsm_core                  |             1.1.0              |     1.2.0      | +PG19，依赖 pg_cron                 |
| gdal38                    |             3.8.5              |     3.8.5      | 停用 EL8 配方目标                   |
| geoip                     |             0.4.0              |     0.4.0      | +PG19                               |
| graphblas                 |             10.5.2             |     10.5.3     | LAGraph、OneSparse 依赖库           |
| h3                        |             4.5.0              |     4.5.0      | PG17–19                             |
| haproxy                   |             3.4.7              |     3.4.8      |                                     |
| hashtypes                 |             0.1.5              |     0.1.5      | PG19 变长数据接口                   |
| hdr_histogram             |             1.0.0              |     1.0.0      | +PG19                               |
| hunspell_*                |              1.0               |      1.0       | 10 种词典 +PG19                     |
| hydra                     |            1.1.2-1             |    1.1.2-2     | PG15–16，位码并入主包               |
| icu_ext                   |             1.11.0             |     1.11.0     | +PG19，PGDG                         |
| imgsmlr                   |              1.0               |      1.0       | +PG19                               |
| index_advisor             |             0.2.1              |     0.2.1      | +PG19                               |
| is_jsonb_valid            |             0.1.4              |     0.1.4      | +PG19                               |
| istore                    |             0.1.12             |     0.1.12     | +PG19                               |
| jdbc_fdw                  |             0.5.0              |     0.5.0      | PG19 兼容补丁                       |
| jev                       |             0.2.1              |     0.2.1      | PG15–17，+PG19                      |
| jsonschema                |            0.1.11-1            |    0.1.11-2    | pgrx 0.20.1                         |
| kafgres                   |             0.3.2              |     0.3.3      | PG15–19，适配 PG19 逻辑解码         |
| kafka_fdw                 |             0.0.3              |     0.0.3      | PG19 tuplestore 接口                |
| keepalived                |            2.4.3-1             |    2.4.3-3     | EL9.9/10.3，PGDG 修订 3             |
| lagraph                   |             1.2.2              |     1.2.2      | 随 GraphBLAS 10.5.3 重建            |
| lead                      |            1.0.6-1             |    1.0.6-2     | PG17–19，适配 PG19 规划器钩子       |
| libduckdb                 |             1.5.5              |     1.5.6      | 等上游调试符号，暂缓发布            |
| libpgfeutils15            |             15.19              |     15.20      | 更新前端静态库                      |
| libpgfeutils16            |             16.15              |     16.16      | 更新前端静态库                      |
| libpgfeutils17            |             17.11              |     17.12      | 更新前端静态库                      |
| libpgfeutils18            |              18.6              |      18.7      | 更新前端静态库                      |
| libx509pq                 |              1.3               |      1.3       | +PG19                               |
| log_fdw                   |              1.5               |      1.5       | +PG19                               |
| logical_ddl               |             0.1.0              |     0.1.0      | PG19 兼容补丁                       |
| login_hook                |              1.9               |      1.9       | +PG19                               |
| lolor                     |             1.2.3              |     1.2.3      | 随 pgEdge 15–18 重建                |
| lower_quantile            |             1.0.3              |     1.0.3      | +PG19                               |
| macavity                  |             0.2.0              |     0.2.0      | PG19 服务端头文件                   |
| md5hash                   |             1.0.1              |     1.0.1      | +PG19                               |
| mimeo                     |             1.5.1              |     1.5.1      | +PG19                               |
| mobilitydb                |             1.3.1              |     1.3.2      | +PG19，保留几何校验                 |
| mongo_fdw                 |             5.5.3              |     5.5.3      | +PG19，libmongoc 2 兼容旧 EJSON     |
| nginx                     |             1.31.8             |    1.31.10     | 主线版                              |
| nginx-module-acme         |          1.31.8+0.4.1          | 1.31.10+0.4.2  | 匹配 NGINX 构建                     |
| nominatim_fdw             |              2.3               |      2.3       | +PG19，PGDG                         |
| numeral                   |             1.3-6              |     1.3-7      | +PG19，位码并入主包                 |
| oai_fdw                   |             1.16.0             |     1.16.0     | +PG19                               |
| omni_*                    | 20250120 / 20250507 / 20251108 |    20260212    | PG15–18，PG19 等待反解析器移植      |
| omnisketch                |             1.0.2              |     1.0.2      | PG19 服务端头文件                   |
| onesparse                 |             1.0.0              |     1.0.0      | GraphBLAS 10.5.3、LAGraph 1.2.2     |
| online_advisor            |              1.0               |      1.0       | PG15–18，PG19 暂缓                  |
| openhalodb-18             |              18.6              |     18.6.1     | 仅配方，含 aux_mysql 1.9            |
| openhalodb-19             |               -                |     19.0.0     | EL9/10，含 aux_mysql 2.0            |
| pagevis                   |              0.1               |      0.1       | +PG19                               |
| parray_gin                |             1.5.0              |     1.5.0      | +PG19                               |
| passwordcheck_cracklib    |             3.2.1              |     3.2.1      | +PG19                               |
| passwordpolicy            |             2.0.6              |     2.0.6      | +PG19，PGDG                         |
| pdu                       |           3.0.25.12            |   3.0.25.12    | PG15–18，PG19 暂缓                  |
| percona-telemetry-agent   |             1.0.3              |       -        | 撤包                                |
| periods                   |             1.2.3              |     1.2.3      | +PG19                               |
| permuteseq                |             1.2.2              |     1.2.2      | PG19 元组头文件                     |
| pg4ml                     |              2.0               |      2.0       | +PG19                               |
| pg_accumulator            |             1.2.0              |     1.2.0      | +PG19                               |
| pg_acl                    |             1.0.4              |     1.0.4      | +PG19                               |
| pg_adhoc                  |              19.0              |      19.0      | PG18–19 工具，PG19 静态链接         |
| pg_agent_gate             |             0.4.1              |     0.4.3      | PG18–19，pgrx 0.20.1                |
| pg_ai_query               |             0.1.1              |     0.1.1      | 修复 EL9/10 的 PG19 构建            |
| pg_anon                   |            3.3.2-1             |    3.3.2-2     | PG15–19，脱敏前信任 anon            |
| pg_arraymath              |              1.1               |      1.1       | PG19 兼容补丁                       |
| pg_ash                    |              1.5               |      1.5       | PG19 仅配方，PG14–18 为 1.2         |
| pg_auditor                |              0.3               |      0.3       | +PG19                               |
| pg_auth_mon               |              5.0               |      5.0       | +PG19，PGDG                         |
| pg_background             |             2.0.4              |     2.0.5      | +PG19，PGDG，报告登记 PID 前退出    |
| pg_base36                 |             1.1.1              |     1.1.1      | +PG19                               |
| pg_base58                 |            0.0.1-2             |    0.0.1-5     | pgrx 0.20.1                         |
| pg_base62                 |             0.0.1              |     0.0.1      | +PG19                               |
| pg_bestmatch              |            0.0.2-1             |    0.0.2-4     | pgrx 0.20.1                         |
| pg_bigm                   |              1.2               |      1.2       | PG15–19，11 月 18 日版，PGDG        |
| pg_bikram_sambat          |             0.1.0              |     0.1.0      | +PG19                               |
| pg_biscuit                |             3.1.0              |     3.1.1      | PG16–19，按上游清单安装 SQL         |
| pg_bulkload               |             3.1.23             |     3.1.23     | PG15–18，PG19 暂缓                  |
| pg_byteamagic             |             0.2.4              |     0.2.4      | +PG19                               |
| pg_bzip                   |             1.0.0              |     1.0.0      | PG19 变长属性头文件                 |
| pg_cardano                |            1.2.0-1             |    1.2.0-4     | pgrx 0.20.1                         |
| pg_cheat_funcs            |              1.0               |      1.0       | PG15–18，PG19 暂缓                  |
| pg_checksums              |              1.4               |      1.4       | +PG19，PGDG                         |
| pg_circuit                |             0.1.0              |     0.1.0      | PG16–18，同版包摘要变化             |
| pg_cjk_parser             |             0.1.0              |     0.1.0      | PG15–18，PG19 暂缓                  |
| pg_clickhouse             |             0.11.1             |     0.11.1     | +PG19                               |
| pg_column_tetris          |             0.1.0              |     0.1.0      | +PG19                               |
| pg_command_fw             |            0.1.0-1             |    0.1.0-4     | pgrx 0.20.1                         |
| pg_convert                |            0.1.0-1             |    0.1.0-4     | pgrx 0.20.1                         |
| pg_cooldown               |              0.1               |      0.1       | +PG19                               |
| pg_country                |             0.0.4              |     0.0.4      | +PG19                               |
| pg_crash                  |              0.3               |      0.3       | +PG19                               |
| pg_csv                    |             1.0.2              |     1.0.2      | +PG19，PGDG                         |
| pg_curl                   |             2.5.0              |     2.5.0      | +PG19                               |
| pg_currency               |             0.0.6              |     0.0.6      | +PG19                               |
| pg_datasentinel           |              1.0               |      1.0       | PG15–18，PG19 测试失败              |
| pg_dbms_metadata          |             1.0.0              |     1.1.0      | PG15/18/19，PGDG，枚举与重载 DDL    |
| pg_describe               |             1.0.0              |     1.0.0      | PG19 tuplestore 接口                |
| pg_dirtyread              |              2.8               |      2.8       | +PG19                               |
| pg_disorder               |             0.1.0              |     0.1.0      | PG19 兼容补丁                       |
| pg_dispatch               |             0.1.5              |     0.1.5      | EL9/10 双架构 +PG19                 |
| pg_drop_events            |             0.1.0              |     0.1.0      | +PG19                               |
| pg_duckdb                 |             1.2.0              |     1.2.2      | DuckDB 2.0.1，可从 1.2.1 升级       |
| pg_ducklake               |            1.0.3-1             |    1.0.3-2     | PG15–18，修复源码包构建             |
| pg_durable                |            0.2.9-1             |    0.2.9-2     | pgrx 0.20.1                         |
| pg_duration               |             1.0.2              |     1.0.2      | PG17–19                             |
| pg_ecdsa                  |              1.0               |      1.0       | +PG19                               |
| pg_emailaddr              |              0-3               |      0-4       | +PG19，位码并入主包                 |
| pg_enigma                 |            0.5.0-1             |    0.5.0-4     | pgrx 0.20.1                         |
| pg_envvar                 |             1.0.1              |     1.0.1      | +PG19                               |
| pg_eviltransform          |             0.0.7              |     0.0.8      | pgrx 0.20.1                         |
| pg_explain_ui             |            0.0.2-4             |    0.0.2-5     | pgrx 0.20.1                         |
| pg_extra_time             |             2.1.0              |     2.1.0      | +PG19，PGDG                         |
| pg_fact_loader            |               -                |     2.0.1      | EL9/10 PG15–19，noarch 补包         |
| pg_failover_slots         |             1.2.1              |     1.2.1      | PG15–18，PG19 槽切换超时            |
| pg_filedump               |              19.0              |      19.0      | 双架构同版本换包                    |
| pg_financial              |             1.0.1              |     1.0.1      | +PG19                               |
| pg_fio                    |              1.0               |      1.0       | +PG19                               |
| pg_flight_recorder        |             2.32.1             |     2.32.1     | +PG19                               |
| pg_fsql                   |             1.1.0              |     1.1.0      | +PG19                               |
| pg_fts                    |             1.16.0             |     1.18.0     | 修复 BM25 统计与断言版自动清理崩溃  |
| pg_geohash                |             1.0-4              |     1.0-5      | +PG19，位码并入主包                 |
| pg_grammar_guard          |             0.4.9              |     0.4.9      | +PG19                               |
| pg_graphql                |            1.6.3-1             |    1.6.3-2     | pgrx 0.20.1                         |
| pg_gzip                   |             1.1.1              |     1.1.1      | +PG19，PGDG                         |
| pg_hashids                |              1.3               |      1.3       | +PG19                               |
| pg_hashlib                |              1.1               |      1.1       | +PG19                               |
| pg_html5_email_address    |             1.2.3              |     1.2.3      | +PG19                               |
| pg_http                   |             1.7.2              |     1.7.2      | +PG19，PGDG                         |
| pg_icu_parser             |             1.0.0              |     1.0.0      | +PG19                               |
| pg_idkit                  |            0.4.0-1             |    0.4.0-4     | pgrx 0.20.1                         |
| pg_improv                 |            0.14.0-1            |    0.14.0-2    | pgrx 0.20.1                         |
| pg_incremental            |             1.6.1              |     1.6.1      | PG16–19                             |
| pg_integrity_checksums    |             2.2.0              |     2.9.1      | +PG19，PG17+ 流式校验               |
| pg_isok                   |             1.4.1              |     1.4.1      | +PG19                               |
| pg_ivm                    |              1.17              |      1.17      | +PG19，PGDG                         |
| pg_jieba                  |             2.0.1              |     2.0.1      | +PG19                               |
| pg_json_diff              |              1.0               |      1.0       | +PG19                               |
| pg_jsonschema             |             0.3.4              |     0.3.4      | pgrx 0.20.1                         |
| pg_kazsearch              |            2.3.0-1             |    2.3.0-2     | PG16–19，pgrx 0.20.1                |
| pg_kpart                  |              1.0               |      1.0       | PG19 规划器钩子                     |
| pg_kv                     |            0.1.0-1             |    0.1.0-2     | pgrx 0.20.1                         |
| pg_lake                   |             3.6.0              |     3.7.0      | PG16–19，8 个扩展共用运行库         |
| pg_later                  |            0.4.0-1             |    0.4.0-5     | pgrx 0.20.1                         |
| pg_lease                  |             0.1.0              |     0.1.0      | +PG19                               |
| pg_lexo                   |            0.6.1-1             |    0.6.1-2     | PG16–19，pgrx 0.20.1                |
| pg_lion                   |             0.3.0              |     0.3.0      | PG16–19                             |
| pg_liquid                 |             0.1.7              |     0.1.7      | +PG19                               |
| pg_living_assertions      |             0.5.10             |     0.5.10     | +PG19                               |
| pg_local_cache            |             3.1.0              |     3.1.0      | PG19 兼容补丁                       |
| pg_math                   |             1.1.0              |     1.1.0      | +PG19                               |
| pg_mentat                 |             1.20.0             |     1.22.0     | pgrx 0.20.1                         |
| pg_meta                   |             0.4.0              |     0.4.0      | +PG19                               |
| pg_mockable               |             1.1.0              |     1.1.0      | +PG19                               |
| pg_money                  |            0.3.0-1             |    0.3.0-2     | pgrx 0.20.1                         |
| pg_mooncake               |             0.3.0              |     0.3.4      | pg_duckdb ≥ 1.2.1，scanner 0.0.5    |
| pg_nanotime               |             0.3.0              |     0.3.0      | PG19 元组头文件                     |
| pg_net                    |         0.20.5 / 0.9.2         | 0.20.5 / 0.9.2 | +PG19，EL9 0.9.2，EL10 0.20.5       |
| pg_noset                  |             0.3.0              |     0.3.0      | +PG19                               |
| pg_oidc_validator_rust    |            0.1.0-2             |    0.1.0-3     | PG18–19，pgrx 0.20.1                |
| pg_opencc                 |             0.1.0              |     0.1.0      | +PG19                               |
| pg_orca                   |             1.0.0              |     1.1.0      | PG18–19，修正 Xerces 与优化器       |
| pg_orphaned               |              1.0               |      1.0       | +PG19                               |
| pg_parquet                |             0.5.1              |     0.6.1      | pgrx 0.20.1                         |
| pg_partman                |             5.5.0              |     5.5.1      | +PG19，修复分区锁等待               |
| pg_pathcheck              |             0.9.1              |     0.9.1      | PG17–18，改用 PGSTY 标识            |
| pg_permissions            |             1.4.1              |      1.6       | +PG19，权限视图纳入 PUBLIC          |
| pg_pinyin                 |             0.0.8              |     0.0.9      | pgrx 0.20.1                         |
| pg_plan_filter            |             1.0.0              |     1.0.0      | PG19 规划器钩子                     |
| pg_policy                 |             0.1.0              |     0.1.0      | +PG19                               |
| pg_polyline               |            0.0.1-1             |    0.0.1-5     | pgrx 0.20.1                         |
| pg_prefix                 |             1.2.11             |     1.2.11     | +PG19，PGDG                         |
| pg_profile                |              4.16              |      4.16      | +PG19，PGDG                         |
| pg_projection             |             1.0.0              |     1.0.0      | +PG19                               |
| pg_protobuf               |              1.0               |      1.0       | +PG19                               |
| pg_qos                    |             1.1.0              |     1.1.0      | PG19 兼容补丁                       |
| pg_query_rewrite          |             0.0.5              |     0.0.5      | PG15–18，PG19 暂缓                  |
| pg_random                 |             2.0.0              |     2.0.0      | +PG19                               |
| pg_rational               |             0.0.3              |     0.0.3      | +PG19                               |
| pg_readme                 |             0.7.1              |     0.7.1      | +PG19，PGDG                         |
| pg_readonly               |             1.0.6              |     1.0.6      | +PG19，PGDG                         |
| pg_redis_pubsub           |             0.0.1              |     0.0.1      | +PG19                               |
| pg_regresql               |             2.1.0              |     2.2.1      | PG15–19，恢复统计，PG19 钩子        |
| pg_relation_sql           |             0.2.2              |     0.2.2      | +PG19                               |
| pg_relusage               |             1.0.2              |     1.0.2      | +PG19                               |
| pg_render                 |            0.1.3-1             |    0.1.3-4     | pgrx 0.20.1                         |
| pg_retry                  |             1.0.0              |     1.0.0      | PG17–19                             |
| pg_rewrite                |              2.2               |      2.2       | +PG19，PGDG                         |
| pg_roaringbitmap          |             1.3.0              |     1.3.0      | +PG19，PGDG                         |
| pg_roast                  |              1.0               |      1.0       | +PG19                               |
| pg_rrf                    |            0.0.3-1             |    0.0.3-4     | pgrx 0.20.1                         |
| pg_rrule                  |             0.3.0              |     0.3.0      | +PG19                               |
| pg_rusage                 |              1.0               |      1.0       | +PG19                               |
| pg_savior                 |             0.1.0              |     0.1.0      | PG19 兼容补丁                       |
| pg_schedoc                |             0.0.2              |     0.0.2      | +PG19                               |
| pg_search                 |             0.26.6             |     0.27.0     | PG15–18，pgrx 0.20.1                |
| pg_semver                 |             0.42.0             |     0.43.0     | +PG19，PGDG，升级前校验 SemVer      |
| pg_session_jwt            |            0.5.0-1             |    0.5.0-3     | pgrx 0.20.1                         |
| pg_similarity             |              1.0               |      1.0       | PG19 8 位类型                       |
| pg_slug_gen               |             1.0.0              |     1.0.0      | +PG19                               |
| pg_smtp_client            |            0.2.1-1             |    0.2.1-4     | pgrx 0.20.1                         |
| pg_snakeoil               |              1.4               |      1.4       | +PG19，PGDG                         |
| pg_sorted_heap            |             0.14.0             |     0.14.0     | PG16–18，PG19 暂缓                  |
| pg_sqlog                  |              1.7               |      1.7       | +PG19                               |
| pg_stat_backtrace         |             1.0.0              |     1.0.0      | +PG19                               |
| pg_stat_ch                |             0.4.0              |     0.4.2      | PG16–19，静态库调试信息             |
| pg_stat_monitor           |             2.4.0              |     2.4.1      | 补 PG18–19，按需生成计划文本        |
| pg_stat_plans             |             2.1.1              |     2.1.1      | PG16–19                             |
| pg_stat_tcpinfo           |              1.1               |      1.1       | +PG19，PGDG                         |
| pg_statecharts            |             0.1.0              |     0.1.0      | PG16–19                             |
| pg_statement_rollback     |              1.6               |      1.6       | PG19 兼容补丁                       |
| pg_statkit                |            1.1.0-1             |    1.1.0-2     | pgrx 0.20.1                         |
| pg_statvfs                |              1.0               |      1.0       | +PG19                               |
| pg_statviz                |             1.2.1              |     1.2.1      | +PG19                               |
| pg_stl                    |             1.0.0              |     1.0.0      | PG19 元组头文件                     |
| pg_store_plans            |              1.10              |      1.10      | PG15–18，PG19 暂缓                  |
| pg_strict                 |            1.0.5-1             |    1.0.5-4     | pgrx 0.20.1                         |
| pg_strom                  |              3.5               |      3.5       | 停用 PG14，EL10 x86_64 保留 3.5     |
| pg_summarize              |            0.0.1-6             |    0.0.1-7     | pgrx 0.20.1                         |
| pg_synonym                |             1.0.0              |     1.0.0      | +PG19                               |
| pg_table_range            |            0.1.2-1             |    0.1.2-2     | PG16–19，pgrx 0.20.1                |
| pg_task                   |             3.0.0              |     3.0.0      | +PG19                               |
| pg_text_semver            |             1.2.1              |     1.2.1      | +PG19                               |
| pg_textsearch             |             1.5.1              |     1.5.1      | PG19 常量上限头文件                 |
| pg_tiktoken               |             0.0.1              |     0.0.1      | pgrx 0.20.1                         |
| pg_tiktoken_c             |              1.1               |      1.1       | +PG19                               |
| pg_timeseries             |             0.2.1              |     0.2.1      | +PG19                               |
| pg_tle                    |             1.5.3              |     1.5.3      | +PG19，PGDG                         |
| pg_tokenizer              |             1.1.0              |     1.3.0      | 缓存提速，原生 tsvector             |
| pg_tracing                |             0.1.3              |     0.1.3      | PG15–18，PG19 暂缓                  |
| pg_track_optimizer        |             0.9.2              |     0.9.2      | PG17–18，PG19 暂缓                  |
| pg_tre                    |             4.6.2              |     4.6.5      | PG17–19，PGXN 源含 TRE、Lime        |
| pg_trickle                |           0.108.3-1            |   0.108.3-2    | PG18–19，pgrx 0.20.1                |
| pg_try_cast               |             1.0.0              |     1.0.0      | PG16–19                             |
| pg_ttl_index              |             3.0.0              |     3.0.0      | +PG19                               |
| pg_turbovec               |             2.15.0             |     2.16.3     | pgrx 0.20.1                         |
| pg_typeid                 |            0.4.1-1             |    0.4.1-2     | pgrx 0.20.1                         |
| pg_tzf                    |            0.3.1-1             |    0.3.1-2     | pgrx 0.20.1                         |
| pg_uint128                |             1.2.0              |     1.3.0      | +PG19，修复运算符交换子             |
| pg_upless                 |             0.0.3              |     0.0.3      | +PG19                               |
| pg_uri                    |           1.20251029           |   1.20251029   | +PG19，PGDG                         |
| pg_utl_smtp               |              2.0               |      2.0       | +PG19，PGDG                         |
| pg_uuid_v8                |             1.1.0              |     1.1.0      | +PG19                               |
| pg_variables              |            1.2.5-1             |    1.2.5-2     | PG15–18，修复记录复制和 EL8 宏      |
| pg_vault                  |             0.3.2              |     0.3.2      | +PG19                               |
| pg_vault_tde              |             1.7.2              |     1.7.2      | EL9/10 同版本换包                   |
| pg_vectorize              |            0.27.1-1            |    0.27.1-2    | pgrx 0.20.1                         |
| pg_vectorsearch           |             0.1.0              |     0.2.0      | PG18–19，无版本号库名               |
| pg_wait_sampling          |             1.1.11             |     1.1.11     | +PG19，PGDG                         |
| pg_warren                 |            0.8.0-1             |    0.8.0-2     | pgrx 0.20.1                         |
| pg_weighted_statistics    |             1.0.0              |     1.0.0      | +PG19                               |
| pg_when                   |             0.1.10             |     0.1.11     | pgrx 0.20.1                         |
| pg_xenophile              |             0.8.3              |     0.8.3      | +PG19                               |
| pg_xxhash                 |             0.0.1              |     0.0.1      | +PG19                               |
| pg_zstd                   |             1.1.2              |     1.1.2      | +PG19                               |
| pgactive                  |             2.1.9              |     2.1.10     | +PG19，需 11 月 PG 安全更新         |
| pgaudit                   |         1.6.3 / 1.7.1          |     1.7.2      | 停用 PG14，PG16–19 由 PGDG 供包     |
| pgautofailover            |              2.2               |      2.2       | PG18，PG19 暂缓                     |
| pgbson                    |             2.2.0              |     2.2.0      | +PG19，PGDG                         |
| pgcalendar                |             1.1.0              |     1.1.0      | EL9/10 双架构 +PG19                 |
| pgclone                   |             4.4.2              |     4.9.0      | +PG19，升级前重启 PG                |
| pgcollection              |             2.1.3              |     2.1.3      | +PG19                               |
| pgcopydb                  |              0.18              |      0.18      | +PG19，静态前端库                   |
| pgcozy                    |              1.0               |      1.0       | +PG19                               |
| pgcryptokey               |              0.85              |      0.85      | +PG19                               |
| pgdd                      |            0.6.1-1             |    0.6.1-4     | pgrx 0.20.1                         |
| pgedge-15                 |             15.19              |     15.20      | LLVM JIT，保留 EL10 调试行号        |
| pgedge-16                 |             16.15              |     16.16      | LLVM JIT，保留 EL10 调试行号        |
| pgedge-17                 |             17.11              |     17.12      | LLVM JIT，保留 EL10 调试行号        |
| pgedge-18                 |              18.6              |      18.7      | LLVM JIT，保留 EL10 调试行号        |
| pgelog                    |             1.0.2              |     1.0.2      | EL9/10 双架构 +PG19                 |
| pgexporter_ext            |             0.2.5              |     0.2.5      | +PG19，PGDG                         |
| pgextwlist                |              1.20              |      1.20      | +PG19，PGDG                         |
| pgfaceting                |             0.2.0              |     0.2.0      | +PG19，PGDG                         |
| pgfincore                 |             1.4.0              |     1.4.0      | +PG19，PGDG                         |
| pggraph                   |            1.2.1-1             |    1.2.1-2     | pgrx 0.20.1                         |
| pghydro                   |              6.6               |      6.6       | +PG19                               |
| pgjq                      |             0.1.0              |     0.1.0      | PG15–17，PG19 暂缓                  |
| pgjwt                     |             0.2.0              |     0.2.0      | +PG19                               |
| pgl_ddl_deploy            |             2.2.1              |     2.2.1      | +PG19，PGDG                         |
| pglinter                  |            2.0.0-1             |    2.0.0-3     | pgrx 0.20.1                         |
| pglite_fusion             |             0.0.7              |     0.0.8      | pgrx 0.20.1                         |
| pglock                    |             1.0.0              |     1.0.0      | EL9/10 双架构 +PG19                 |
| pglogical_ticker          |             1.4.1              |     1.4.1      | PG15–17，+PG19                      |
| pgmb                      |             1.0.0              |     1.0.0      | +PG19                               |
| pgmemcache                |             2.3.0              |     2.3.0      | PG15/19 配方，EL 由 PGDG 供包       |
| pgmemento                 |             0.7.4              |     0.7.4      | +PG19                               |
| pgmeminfo                 |             1.0.1              |     1.0.1      | +PG19                               |
| pgml                      |             2.10.0             |     2.10.0     | 停用 PG14，保留 PG15–17             |
| pgmnemo                   |             0.21.0             |     0.21.0     | PG17–19                             |
| pgmonitor                 |             2.2.0              |     2.2.0      | +PG19                               |
| pgmp                      |             1.0.6              |     1.0.6      | +PG19                               |
| pgmq                      |             1.13.1             |     1.13.2     | +PG19，PGDG                         |
| pgmqtt                    |            0.5.1-1             |    0.5.1-2     | pgrx 0.20.1                         |
| pgnodemx                  |             2.0.1              |     2.0.1      | PG19 tuplestore 接口                |
| pgpcre                    |           0.20190509           |   0.20190509   | EL9 +PG19，PCRE1                    |
| pgpdf                     |             0.1.0              |     0.1.0      | PG19 Datum 指针                     |
| pgproto                   |             0.5.0              |     0.5.0      | +PG19                               |
| pgq                       |             3.5.2              |     3.5.2      | +PG19，PGDG                         |
| pgqr                      |              1.0               |      1.0       | +PG19                               |
| pgrdf                     |            0.6.40-1            |    0.6.40-2    | pgrx 0.20.1                         |
| pgroonga                  |             4.1.0              |     4.1.0      | +PG19                               |
| pgs3                      |            0.1.1-1             |    0.1.1-2     | PG17–19，pgrx 0.20.1                |
| pgsentinel                |             1.5.2              |     1.5.2      | +PG19，PGDG                         |
| pgsmcrypto                |            0.1.1-1             |    0.1.1-4     | pgrx 0.20.1                         |
| pgsodium                  |             3.1.11             |     3.1.11     | +PG19，PGDG                         |
| pgsparql                  |              1.0               |      1.0       | +PG19                               |
| pgsphere                  |             1.5.2              |     1.5.2      | +PG19                               |
| pgspider_ext              |             1.3.0              |     1.3.0      | PG19 兼容补丁                       |
| pgsql_tweaks              |             1.1.0              |     1.1.0      | +PG19，PGDG                         |
| pgsqlmock                 |             1.0.1              |     1.0.1      | +PG19                               |
| pgtde-18                  |              18.6              |      18.7      | Percona 18.7.1，pg_tde 2.2.2        |
| pgtde-18-contrib          |              18.6              |      18.7      | pgvector、wal2json、set_user        |
| pgtde-19                  |               -                |      19.0      | Percona 19.0.1，pg_tde 2.3.0        |
| pgtde-19-contrib          |               -                |      19.0      | PostGIS 3.7.0，地址标准化、TIGER    |
| pgtelemetry               |              1.7               |      1.7       | +PG19                               |
| pgtt                      |              4.6               |      4.6       | +PG19，PGDG                         |
| pguint                    |           1.20260630           |   1.20260630   | +PG19                               |
| pgunit                    |              7.10              |      7.10      | +PG19，PGDG                         |
| pgvector                  |             0.8.7              |     0.8.7      | +PG19，PGDG                         |
| pgvectorscale             |             0.9.1              |     0.9.1      | 停用 PG14，保留 PG15–18             |
| pgwasm                    |            0.1.0-1             |    0.1.0-2     | pgrx 0.20.1                         |
| pgx_ulid                  |            0.2.3-1             |    0.2.3-4     | pgrx 0.20.1                         |
| pgxicor                   |             0.1.1              |     0.1.1      | PG19 兼容补丁                       |
| pldebugger                |              1.10              |      1.10      | PG19 兼容补丁                       |
| pljs                      |             1.0.5              |     1.0.5      | PG15–18，PG19 暂缓                  |
| pllua                     |             2.0.12             |     2.0.12     | PG15–18，PG19 暂缓                  |
| plpgsql_check             |            2.10.16             |     2.11.0     | +PG19，PGDG                         |
| plphp                     |              2.6               |      2.6       | EL9/10 +PG19，嵌入 PHP ≥ 8.1        |
| plproxy                   |             2.12.0             |     2.12.0     | +PG19，PGDG                         |
| plprql                    |            18.0.2-1            |    18.0.2-2    | pgrx 0.20.1                         |
| plr                       |            8.4.8.10            |    8.4.8.11    | +PG19，PGDG                         |
| plruby                    |             2.5.0              |     2.5.0      | PG15–18，PG19 暂缓                  |
| plv8                      |            3.2.5-1             |    3.2.5-2     | PG15–19，保留 V8 调试符号           |
| plx                       |             2.0.1              |     3.1.0      | PG15–19，新增 Lua、C# 方言          |
| pointcloud                |             1.2.5              |     1.2.5      | PG19 兼容补丁                       |
| postbis                   |              1.0               |      1.0       | +PG19                               |
| postgis                   |             3.7.0              |     3.7.0      | PG15–18 配方，PG19 由 PGDG 供包     |
| postgis_tiger_geocoder    |             2025.2             |     2025.2     | PG16–19                             |
| powa                      |             5.3.0              |     5.3.0      | +PG19，PGDG                         |
| preprepare                |             0.9-2              |     0.9-3      | +PG19，位码并入主包                 |
| proj96                    |             9.6.2              |     9.6.2      | 停用 EL8 配方目标                   |
| provsql                   |             1.13.1             |     1.14.0     | +PG19 溯源查询                      |
| psql_bm25s                |             0.4.14             |     0.4.14     | PG19 兼容补丁                       |
| q3c                       |             2.0.6              |     2.0.6      | +PG19，PGDG                         |
| qdgc                      |             0.1.0              |     0.1.0      | PG15–19，PGXN 纯 SQL 版             |
| quantile                  |             1.1.8              |     1.1.8      | +PG19                               |
| rdf_fdw                   |             3.1.0              |     3.1.0      | +PG19                               |
| rdkit                     |            202609.2            |    202609.2    | PG15–18 数据库扩展                  |
| re2                       |             0.4.1              |     0.4.1      | PG16–19                             |
| redis                     |             7.2.17             |     7.2.17     | 服务端与开发包摘要变化              |
| redis_fdw                 |              2.0               |      2.0       | +PG19                               |
| repmgr                    |             5.5.1              |     5.5.1      | PG19 C11 编译                       |
| rum                       |             1.3.15             |     1.3.15     | PG19 兼容补丁                       |
| safeupdate                |              1.7               |      1.7       | +PG19，PGDG                         |
| scws                      |             1.2.3              |     1.2.3      | 改用 PGSTY 标识                     |
| sequential_uuids          |             1.0.3              |     1.0.3      | +PG19                               |
| session_variable          |              3.6               |      3.6       | +PG19                               |
| shacrypt                  |              1.1               |      1.1       | +PG19                               |
| smlar                     |             1.0-2              |     1.0-3      | +PG19，位码并入主包                 |
| snowflake                 |             2.6.0              |     2.6.1      | 随 pgEdge 15–18 提供                |
| spock                     |             5.0.13             |     5.0.14     | 随 pgEdge 15–18 提供                |
| sqlite_fdw                |             2.5.0              |     2.5.0      | PG19 兼容补丁                       |
| sslutils                  |             1.4.1              |     1.4.2      | PG15–19，修复 SQL 与权限            |
| stannum                   |            0.1.0-1             |    0.1.0-2     | PG17–18，pgrx 0.20.1                |
| storage_engine            |             2.4.0              |     2.4.0      | +PG19                               |
| supautils                 |             4.0.0              |     4.0.1      | +PG19                               |
| system_stats              |              4.1               |      4.1       | +PG19，PGDG                         |
| table_log                 |             0.6.4              |     0.6.4      | +PG19                               |
| table_version             |             1.11.1             |     1.11.1     | +PG19，noarch 脚本包                |
| temporal_tables           |             1.2.2              |     1.2.2      | PG19 哈希表分配器                   |
| textsearch_intl           |             1.0.1              |     1.0.1      | +PG19                               |
| timescaledb               |             2.31.0             |     2.32.1     | 需 PG16.16+/17.12+/18.7+，PG19 暂缓 |
| timescaledb_toolkit       |             1.27.0             |     1.28.0     | PG16–19，pgrx 0.20.1                |
| timestamp9                |             1.4.0              |     1.4.0      | +PG19，PGDG                         |
| toastinfo                 |              1.7               |      1.7       | +PG19                               |
| topn                      |             2.7.1              |     2.7.1      | +PG19，PGDG                         |
| ulak                      |             0.2.0              |     0.3.0      | PG19 numeric，EL8 回退 curl 调用    |
| url_encode                |             1.2.5              |     1.2.5      | +PG19                               |
| valkey                    |             9.1.3              |     9.1.4      | 移除 EL8 ARM64 补丁                 |
| vasco                     |             0.1.0              |     0.1.0      | PG19 元组头文件                     |
| vchord                    |             1.3.0              |     1.5.0      | EL8 保留 1.3.0                      |
| vchord_bm25               |             1.1.0              |     1.3.0      | 保留格式 4 索引                     |
| vgram                     |              1.0               |      1.0       | PG19 兼容补丁                       |
| wal2mongo                 |             1.0.7              |     1.0.7      | PG19 兼容补丁                       |
| wrappers                  |            0.6.4-1             |    0.6.4-2     | PG15–19，修复 x86_64 CityHash       |
| zhparser                  |              2.3               |      2.3       | PG19 系统缓存头文件                 |
{.package-changelog .wide .expand}

在 Debian 13 x86_64 上，PG17.11 分别预加载这三个搜索扩展均缺少 `heap_datum_check`，PG17.12 联合查询通过。

PG19 的 `decoderbufs` 需设置 `output_plugin_libraries=decoderbufs`。PG15–19 的 `pg_mooncake` 0.3.4 支持从 0.3.0–0.3.3 直接升级。

`pgtde-18-contrib` 包含 pgvector 0.8.7、wal2json 2.7 与 set_user 4.3.0。

## 2026-11-10 {.update date="2026-11-10"}

| 名称                   | 旧版本       | 新版本       | 说明                                         |
| :--------------------- | :----------- | :----------- | :------------------------------------------- |
| documentdb             | 1.0-1PGSTY   | 1.0-2PGSTY   | PG15-18；PostGIS 3.7                         |
| login_hook             | 1.8          | 1.9          | PG14-17 PGDG；PG18 Pigsty                    |
| mobilitydb             | 1.3.1-1PGSTY | 1.3.1-2PGSTY | PG14-18；PostGIS 3.7                         |
| orioledb-16            | 1.10.1       | 1.10.3       | PG16.15 内核；SQL 1.10                       |
| orioledb-17            | 1.10.1       | 1.10.3       | PG17.11 内核；SQL 1.10                       |
| orioledb-18            | 1.10.1       | 1.10.3       | PG18.6 内核；SQL 1.10                        |
| pg_clickhouse          | 0.11.0       | 0.11.1       | PG14-18；SQL 0.11                            |
| pg_curl                | 2.4.6        | 2.5.0        | PG14-18；SQL 2.5                             |
| pg_improv              | 0.12.2       | 0.14.0       | PG15-18；pgrx 0.19.3                         |
| pg_integrity_checksums | 2.1.0        | 2.2.0        | PG14-18；SQL 2.2                             |
| pg_mentat              | 1.19.1       | 1.20.0       | PG14-18                                      |
| pg_search              | 0.26.5       | 0.26.6       | PG15-18；需预加载；MPP JoinScan 已知崩溃风险 |
| pg_tokenizer           | 1.0.0        | 1.1.0        | PG14-18；原生 tsvector                       |
| pg_tre                 | 4.6.1        | 4.6.2        | PG17-18                                      |
| pghydro                | 6.6-1PIGSTY  | 6.6-2PGSTY   | PG14-18；PostGIS 3.7；noarch                 |
| q3c                    | 2.0.5        | 2.0.6        | PGDG 软件包                                  |
| repmgr                 | 5.5.0        | 5.5.1        | PGDG 软件包                                  |
| vchord                 | 1.2.0-2PGSTY | 1.3.0-1PGSTY | PG14-18                                      |
| vchord_bm25            | 1.0.0        | 1.1.0        | PG14-18；原生 tsvector                       |
{.wide .expand}

## 2026-11-05 {.update date="2026-11-05"}

| 名称                      | 旧版本           | 新版本                      | 说明                                                                 |
|:--------------------------|:-----------------|:----------------------------|:---------------------------------------------------------------------|
| address_standardizer      | -                | 3.7.0-1PGSTY                | EL8 补包；独立包；SQL 3.7；含 data_us；不依赖 PostGIS                |
| agensgraph-18             | 2.18.6.0         | 2.18.6.1                    | PG18.6 内核与配套扩展                                                |
| cat_tools                 | 0.3.0            | 0.4.0                       | 纯 SQL                                                               |
| cloudberry                | 2.1.0            | 2.2.0                       | 内核与配套扩展                                                       |
| cloudberry-backup         | 2.1.0            | 2.2.0                       | 六个备份恢复工具                                                     |
| cloudberry-pxf            | 2.1.0            | 2.2.0                       | 配套 Cloudberry 2.2.0；含 pxf/pxf_fdw                                |
| containerd.io             | -                | 2.4.2-3                     | 官方 RPM                                                             |
| docker-buildx-plugin      | -                | 0.38.1                      | 官方 RPM                                                             |
| docker-ce                 | -                | 29.9.2                      | 官方 RPM                                                             |
| docker-ce-cli             | -                | 29.9.2                      | 官方 RPM                                                             |
| docker-ce-rootless-extras | -                | 29.9.2                      | 官方 RPM                                                             |
| docker-compose-plugin     | -                | 5.7.0                       | 官方 RPM                                                             |
| graphblas                 | 10.5.0           | 10.5.2                      | 运行库与开发包；ABI 10                                               |
| lagraph                   | 1.2.2            | 1.2.2                       | 使用 GraphBLAS 10.5.2 重建                                           |
| nginx                     | -                | 1.31.8                      | 官方 RPM                                                             |
| nginx-module-acme         | -                | 1.31.8+0.4.1                | 官方 RPM                                                             |
| onesparse                 | 1.0.0-1PGSTY     | 1.0.0-2PGSTY                | PG18；随 GraphBLAS/LAGraph 重建；SQL 0.1.0；需预加载                 |
| orioledb-16               | 1.10~beta19      | 1.10.1                      | PG16.15 内核；SQL 1.10                                               |
| orioledb-17               | 1.10~beta19      | 1.10.1                      | PG17.11 内核；SQL 1.10                                               |
| orioledb-18               | 1.10~beta19      | 1.10.1                      | PG18.6 内核；SQL 1.10                                                |
| pg_agent_gate             | 0.3.0            | 0.4.1                       | PG18；修复代理角色逃逸；需预加载                                     |
| pg_duckdb                 | 1.1.1            | 1.2.0                       | DuckDB 2.0.0；与 duckdb_fdw 冲突                                     |
| pg_fts                    | 1.15.1           | 1.15.2                      | PG17-18；修复 top-k 与删除后性能退化                                 |
| pg_graphql                | 1.6.2            | 1.6.3                       | 修复 nodeId 的带引号主键                                             |
| pg_integrity_checksums    | 2.0.2            | 2.1.0                       | 统一逻辑字节序；从 2.0.0 升级需重算 Hash/系统目录基线                |
| pg_lake                   | 3.5.9            | 3.5.10                      | PG16-18；仅 EL9/10；八个扩展，SQL 3.5；Brotli 安全修复               |
| pg_living_assertions      | 0.5.10           | 0.5.10                      | 纯 SQL；全平台重建                                                   |
| pg_mentat                 | 1.18.0           | 1.19.0                      | 修复并发写入与 RLS；升级需持锁                                       |
| pg_mooncake               | 0.2.0            | 0.3.0-1PGSTY                | PGSTY 分支；适配 pg_duckdb 1.2.0 / DuckDB 2.0.0；缺少 0.2.0 升级脚本 |
| pg_parquet                | 0.5.1-3PIGSTY    | 0.5.1-4PGSTY                | 修复流式 COPY 临时文件泄漏                                           |
| pg_tokenizer              | 0.1.1            | 1.0.0                       | PGSTY 分支；原生 tsvector；外置 Lindera 6 词典                       |
| pg_tre                    | 4.5.3            | 4.6.1                       | PG17-18；修复 sparsemap 越界；优化匹配                               |
| pgaudit                   | 1.6.3 / 1.7.1    | 1.6.3-1PGSTY / 1.7.1-1PGSTY | PG14/15；统一 pgaudit_$v 包名并兼容 PGDG 旧名；PG16-18 复用 PGDG     |
| pgdog                     | 0.1.62           | 0.1.63                      | PostgreSQL 连接池                                                    |
| polardb-17                | 17.11.1.0-1PGSTY | 17.11.1.0-2PGSTY            | PG17.11 内核与扩展；使用新版 PolarStore SDK 重建                     |
| polarstore                | 1.2.42-2PGSTY    | 1.2.42-3PGSTY               | 使用 zlog 1.2.20 重建                                                |
| postgis                   | 3.6.4            | 3.7.0-1PGSTY                | EL8 补包；EL9/10 由 PGDG 主供                                        |
| postgis_tiger_geocoder    | -                | 2025.2-1PGSTY               | EL8 PG16-18 补包；独立 noarch 包                                     |
| provsql                   | 1.13.0           | 1.13.1                      | 修复电路大小与取消操作；需预加载                                     |
| redis                     | 7.2.16           | 7.2.17-1PGSTY               | 含开发包                                                             |
| valkey                    | 9.1.2            | 9.1.3-1PGSTY                | 安全更新；含开发包                                                   |
| vchord                    | 1.1.1            | 1.2.0-2PGSTY                | PGSTY 分支重建；vchordg/halfvec 严格排序仍需重排候选                 |
| vchord_bm25               | 0.3.0            | 1.0.0                       | PGSTY 分支；原生 tsvector；不支持从 0.3.x 原地升级                   |
| zlog                      | 1.2.18           | 1.2.20                      | 联动重建 PolarStore 与 PolarDB                                       |
{.wide .expand}


## 2026-10-31 {.update date="2026-10-31"}

| 名称                    | 旧版本           | 新版本           | 说明                                                     |
|:------------------------|:-----------------|:-----------------|:---------------------------------------------------------|
| emaj                    | 5.0.0            | 5.0.1            | PG14-18；修复 emaj_adm 权限提升与并行回滚问题            |
| groonga                 | 16.1.4           | 16.1.5           | EL8/9/10；x86_64/aarch64；含 libs/devel；已本地入库      |
| groonga-tokenizer-mecab | 16.1.4           | 16.1.5           | EL8/9/10；x86_64/aarch64；MeCab 分词器；已本地入库       |
| pg_anon                 | 3.2.3            | 3.3.2            | PG14-18；pgrx 0.19.3；安全更新；需要删除并重建           |
| pg_fts                  | 1.14.3           | 1.15.1           | PG17-18；修复配置分析器分块重解析                        |
| pg_improv               | 0.12.1           | 0.12.2           | PG15-18；pgrx 0.19.3；修复空闲同步工作进程               |
| pg_integrity_checksums  | 2.0.0            | 2.0.2            | PG14-18；兼容 PostgreSQL 19 API；SQL 升级为空操作        |
| pg_search               | 0.26.3           | 0.26.4           | PG15-18；pgrx 0.19.3；需要预加载；已本地入库             |
| pgmnemo                 | 0.20.0           | 0.21.0           | PG17-18；pg_dump 会保留语料表和序列                      |
| pgroonga                | 4.1.0-3PGSTY.el9 | 4.1.0-4PGSTY.el9 | PG14-18；EL9 修订；EL8/10 以 2PGSTY 重建；Groonga 16.1.5 |
{.wide .expand}



## 2026-10-29 {.update date="2026-10-29"}

| 名称                   | 旧版本        | 新版本       | 备注                                        |
|:-----------------------|:--------------|:-------------|:--------------------------------------------|
| credcheck              | 4.7           | 6.0          | PG14-18；EL8 安全补包                       |
| oai_fdw                | -             | 1.16.0       | PG14-18；OAI-PMH FDW；SQL 1.16              |
| pg_agent_gate          | -             | 0.3.0        | PG18；预览版；需预加载                      |
| pg_fts                 | 1.14.2        | 1.14.3       | PG17-18                                     |
| pg_improv              | 0.10.0        | 0.12.1       | PG15-18                                     |
| pg_integrity_checksums | -             | 2.0.0        | PG14-18；原 pg_checksums SQL 扩展           |
| pg_stat_tcpinfo        | -             | 1.1          | PG14-18；PGDG 主供，Pigsty 补充             |
| pg_tre                 | 4.5.2         | 4.5.3        | PG17-18                                     |
| pg_turbovec            | 2.14.1        | 2.15.0       | PG14-18                                     |
| pgmb                   | 1.0.0-1PIGSTY | 1.0.0-2PGSTY | PG14-18；修复 schema 创建与 pgsql_http 依赖 |
{.wide .expand}




## 2026-10-24 {.update date="2026-10-24"}

| 名称                    | 旧版本           | 新版本           | 备注                                             |
|:------------------------|:-----------------|:-----------------|:-------------------------------------------------|
| citus                   | 14.2.0           | 14.3.0           | PG16-18；含 citus_columnar                       |
| codesystem              | -                | 0.2.1            | PG14-18；SQL 版本 0.2.0                          |
| documentdb              | 0.117            | 1.0              | PG16-18；移除 PG15；含 core/extended_rum         |
| duckdb_fdw              | 1.4.3            | 2.0.2            | PG15-18；DuckDB 2.0.0；与 pg_duckdb 互斥         |
| encsearch               | -                | 0.1.1            | PG17；加密搜索                                   |
| groonga                 | 16.1.3           | 16.1.4           | 仅 EL9 双架构；含 libs/devel                     |
| groonga-tokenizer-mecab | 16.1.3           | 16.1.4           | 仅 EL9 双架构；MeCab 分词插件                    |
| haproxy                 | 3.4.4            | 3.4.7            | 含文档子包                                       |
| hdr_histogram           | -                | 1.0.0            | PG14-18；SQL 版本 1.0                            |
| ivorysql-contrib        | 5.4              | 5.6              | PG18（IvorySQL）；含 38 个扩展                   |
| jsonschema              | 0.1.10           | 0.1.11           | PG14-18；pgrx 0.19.3                             |
| lead                    | -                | 1.0.6            | PG17-18；扩展名 tin；开发快照                    |
| pg_adhoc                | 17.4             | 19.0             | 含 pg_filedump                                   |
| pg_fts                  | 1.13.0           | 1.14.1           | PG17-18                                          |
| pg_improv               | -                | 0.10.0           | PG15-18；公式增量重算                            |
| pg_ivm                  | 1.16             | 1.17             | PG14-18                                          |
| pg_kv                   | -                | 0.1.0            | PG15-18；非持久化共享内存 KV                     |
| pg_lease                | -                | 0.1.0            | PG14-18；纯 SQL                                  |
| pg_mentat               | 1.14.0           | 1.18.0           | PG14-18；修复可信安装的搜索路径问题              |
| pg_nanotime             | -                | 0.2.0            | PG17-18；纳秒时间戳；预览版                      |
| pg_regresql             | 2.0.0            | 2.1.0            | PG14-18；SQL 版本 2.0                            |
| pg_relusage             | 1.0.1            | 1.0.2            | PG14-18；需加载                                  |
| pg_search               | 0.26.1           | 0.26.3           | PG15-18；pgrx 0.19.3；需预加载                   |
| pg_synonym              | -                | 1.0.0            | PG15-18；SQL 版本 1.0                            |
| pg_table_range          | -                | 0.1.2            | PG16-18；范围剪枝                                |
| pg_tre                  | -                | 4.5.2            | PG17-18；近似正则匹配                            |
| pg_try_cast             | -                | 1.0.0            | PG16-18；SQL 版本 1.0                            |
| pg_turbovec             | 2.12.1           | 2.14.1           | PG14-18；修复并发与 VACUUM 问题                  |
| pgbson                  | 2.1.0            | 2.2.0            | PG14-18；RPM 包名 postgresbson                   |
| pgdog                   | 0.1.57           | 0.1.62           | PostgreSQL 连接池                                |
| pgmq                    | 1.13.0           | 1.13.1           | PG14-18；纯 SQL                                  |
| pgroonga                | 4.1.0-2PGSTY.el9 | 4.1.0-3PGSTY.el9 | PG14-18；仅 EL9 双架构；使用 Groonga 16.1.4 重建 |
| pgsql_tweaks            | 1.0.5            | 1.1.0            | PG14-18；纯 SQL                                  |
| provsql                 | 1.12.0           | 1.13.0           | PG14-18；修复 EL8 浮点格式                       |
| stannum                 | -                | 0.1.0            | PG17-18；开发快照                                |
| textsearch_intl         | 1.0.0            | 1.0.1            | PG14-18；SQL 版本 1.0；DEB 保持 1.0.0            |
| timescaledb             | 2.30.2           | 2.31.0           | PG16-18；TSL                                     |
| valkey                  | 9.1.1            | 9.1.2            | 含开发子包                                       |
{.wide .expand}




## 2026-10-15 {.update date="2026-10-15"}

| 名称                    | 旧版本           | 新版本               | 备注                                                           |
|:------------------------|:-----------------|:---------------------|:---------------------------------------------------------------|
| groonga                 | 16.1.3-1.el9     | 16.1.3-1.el9.PGSTY.1 | 仅 EL9 双架构；含 libs/devel；修复 simdjson ABI；本地已入库    |
| groonga-tokenizer-mecab | 16.1.3-1.el9     | 16.1.3-1.el9.PGSTY.1 | 仅 EL9 双架构；与 Groonga 配套；本地已入库                     |
| lolor                   | 1.2.2            | 1.2.3                | 随 pgEdge 15-18 更新                                           |
| pg_durable              | 0.2.8            | 0.2.9                | PG14-18；需预加载；本地已入库                                  |
| pg_fts                  | 1.9.0            | 1.13.0               | PG17-18；本地已入库                                            |
| pg_icu_parser           | -                | 1.0.0                | PG14-18；EL8/9/10 x86_64/aarch64；修复 PG18 兼容性；本地已入库 |
| pg_mentat               | 1.10.3           | 1.14.0               | PG14-18；pgrx 0.19.3；本地已入库                               |
| pg_relusage             | 0.0.1            | 1.0.1                | PG14-18；需加载；本地已入库                                    |
| pg_turbovec             | 2.10.3           | 2.12.1               | PG14-18；pgrx 0.19.3；本地已入库                               |
| pg_vectorsearch         | -                | 0.1.0                | PG18；Alpha；本地已入库                                        |
| pgedge-15               | 15.19-2PGSTY     | 15.19-3PGSTY         | 含 Spock 5.0.13、LOLOR 1.2.3；本地已入库                       |
| pgedge-16               | 16.15-2PGSTY     | 16.15-3PGSTY         | 含 Spock 5.0.13、LOLOR 1.2.3；本地已入库                       |
| pgedge-17               | 17.11-2PGSTY     | 17.11-3PGSTY         | 含 Spock 5.0.13、LOLOR 1.2.3；本地已入库                       |
| pgedge-18               | 18.6-2PGSTY      | 18.6-3PGSTY          | 含 Spock 5.0.13、LOLOR 1.2.3；本地已入库                       |
| pgroonga                | 4.1.0-1PGSTY.el9 | 4.1.0-2PGSTY.el9     | 仅 EL9 双架构；PG14-18；要求修复版 Groonga；本地已入库         |
| plpgsql_check           | 2.10.14          | 2.10.15              | PG14-18；SQL 版本 2.10；本地已入库                             |
| spock                   | 5.0.12           | 5.0.13               | 随 pgEdge 15-18 更新；需预加载                                 |
| textsearch_intl         | -                | 1.0.0                | PG14-18；EL8/9/10 x86_64/aarch64；未发布快照；本地已入库       |
{.wide .expand}




## 2026-10-11 {.update date="2026-10-11"}

| 名称                    | 旧版本          | 新版本          | 备注                                              |
|:------------------------|:----------------|:----------------|:--------------------------------------------------|
| arrow                   | 22.0.0          | 25.0.1          | 含 compute/devel；ABI 2500；本地已入库            |
| groonga                 | 15.1.8          | 16.1.3          | 含 libs/devel；上游包；本地已入库                 |
| groonga-tokenizer-mecab | 15.1.8          | 16.1.3          | MeCab 分词插件；本地已入库                        |
| pg_background           | 2.0.4-1PGSTY    | 2.0.4-2PGSTY    | PG14-18；移除下游升级补丁；已构建，待入库         |
| pg_fts                  | 1.9.0           | 1.12.0          | PG17-18；已构建，待入库                           |
| pg_grammar_guard        | 0.4.1           | 0.4.9           | PG14-18；Apache-2.0；已构建，待入库               |
| pg_living_assertions    | 0.5.1           | 0.5.10          | PG14-18；纯 SQL；Apache-2.0；已构建，待入库       |
| pg_local_cache          | 2.0.4           | 3.1.0           | PG14-18；OpenSSL 依赖；已构建，待入库             |
| pg_mentat               | 1.10.3          | 1.11.1          | PG14-18；pgrx 0.19.3；已构建，待入库              |
| pg_search               | 0.26.0          | 0.26.1          | PG15-18；pgrx 0.19.3；已构建，待入库              |
| pg_semver               | 0.41.0          | 0.42.0          | PG14-18；本地已入库                               |
| pg_tle                  | 1.5.2           | 1.5.3           | PG14-18；已构建，待入库                           |
| pg_trickle              | 0.108.1         | 0.108.3         | PG18；pgrx 0.19.3；已构建，待入库                 |
| pg_turbovec             | 2.10.3          | 2.12.0          | PG14-18；pgrx 0.19.3；已构建，待入库              |
| pgrdf                   | 0.6.39          | 0.6.40          | PG14-18；pgrx 0.19.3；已构建，待入库              |
| pgroonga                | 4.0.9           | 4.1.0           | PG14-18；含 pgroonga_database；本地已入库         |
| plpgsql_check           | 2.10.11         | 2.10.14         | PG14-18；SQL 版本 2.10；本地已入库                |
| rdkit                   | 202609.1-1PGSTY | 202609.1-2PGSTY | PG14-18；EL9/10；移除下游升级补丁；已构建，待入库 |
| timescaledb             | 2.30.2          | 2.30.2          | PG16-18；TSL；同版本重构建；待入库                |
{.wide .expand}




## 2026-10-06 {.update date="2026-10-06"}

| 名称                   | 旧版本              | 新版本       | 备注                                                                            |
|:-----------------------|:--------------------|:-------------|:--------------------------------------------------------------------------------|
| acdat                  | 0.1.1               | 0.1.1        | PG14-18；已有扩展首次正式全量入库；80 主包                                      |
| addressing_dictionary  | -                   | 1.1          | PG14-18；纯 SQL                                                                 |
| agensgraph-18          | -                   | 2.18.4.0     | PG18.4；保留 AgensGraph 17                                                      |
| babelfish-17           | 5.4.0               | 5.7.0        | PG17.11；含四个配套扩展                                                         |
| babelfish-18           | 6.0.0               | 6.2.0        | PG18.6；含四个配套扩展                                                          |
| colnames               | -                   | 1.7.1        | PG14-18；SQL 1.7.0                                                              |
| edtf_postgres          | -                   | 1.2.3        | PG14-18                                                                         |
| is_jsonb_valid         | -                   | 0.1.4        | PG14-18                                                                         |
| istore                 | -                   | 0.1.12       | PG14-18                                                                         |
| jev                    | 0.2.0               | 0.2.1        | PG14-17                                                                         |
| jsonschema             | 0.1.9               | 0.1.10       | PG14-18                                                                         |
| kafgres                | 0.1.0               | 0.3.0        | PG16                                                                            |
| libx509pq              | -                   | 1.3          | PG14-18                                                                         |
| lolor                  | 1.2.2               | 1.2.2        | PG15-18；随 pgEdge 重构建；SQL 版本不变                                         |
| macavity               | 0.1.0               | 0.2.0        | PG16-18；故障注入；仅限测试                                                     |
| mobilitydb             | 1.3.0               | 1.3.1        | PG14-18；含 mobilitydb_datagen；补齐 32 个 DEB                                  |
| nominatim_fdw          | 2.2.0               | 2.3          | PG14-18；RPM 主供 PGDG；同版本 Pigsty 补位包并存                                |
| orioledb-16            | 1.8-beta16          | 1.10~beta19  | PG16.15；含 OrioleDB 扩展                                                       |
| orioledb-17            | 1.8-beta16          | 1.10~beta19  | PG17.11；含 OrioleDB 扩展                                                       |
| orioledb-18            | 1.8-beta16          | 1.10~beta19  | PG18.6；含 OrioleDB 扩展                                                        |
| passwordcheck_cracklib | 3.2.0               | 3.2.1        | PG14-18                                                                         |
| pg_anon                | 3.2.2               | 3.2.3        | PG14-18；扩展名 anon；按上游 drop/recreate 流程升级                             |
| pg_background          | 2.0.3               | 2.0.4        | PG14-18；恢复最新主包，补齐全平台                                               |
| pg_clickhouse          | 0.10.0              | 0.11.0       | PG14-18；SQL 版本 0.11                                                          |
| pg_eviltransform       | 0.0.5               | 0.0.7        | PG14-18                                                                         |
| pg_fts                 | 1.8.3               | 1.9.0        | PG17-18                                                                         |
| pg_h3                  | 4.2.3               | 4.5.0        | PG14-18；含 h3_postgis；新增 50 个 DEB；按上游迁移指南升级                      |
| pg_ivm                 | 1.15                | 1.16         | PG14-18；恢复最新主包，补齐全平台                                               |
| pg_json_diff           | -                   | 1.0          | PG14-18                                                                         |
| pg_lake                | 3.5.1               | 3.5.3        | PG16-18；含 8 个 SQL 扩展；SQL 仍为 3.5；仅 EL9/10                              |
| pg_lexo                | -                   | 0.6.1        | PG16-18；SQL 0.6.0；修复序号生成与排序                                          |
| pg_living_assertions   | 0.4.2               | 0.5.1        | PG14-18                                                                         |
| pg_mentat              | 1.6.0               | 1.10.3       | PG14-18                                                                         |
| pg_money               | -                   | 0.3.0        | PG14-18                                                                         |
| pg_pinyin              | 0.0.6               | 0.0.8        | PG14-18                                                                         |
| pg_profile             | 4.16                | 4.16         | PG14-18；恢复 30 个 RPM；纯 SQL；版本不变                                       |
| pg_rusage              | -                   | 1.0          | PG14-18                                                                         |
| pg_search              | 0.25.9              | 0.26.0       | PG15-18；需预加载                                                               |
| pg_stat_ch             | 0.3.6               | 0.4.0        | PG16-18；新增 EL8 覆盖；DEB 保留 0.3.6                                          |
| pg_statkit             | -                   | 1.1.0        | PG14-17                                                                         |
| pg_statvfs             | -                   | 1.0          | PG14-18                                                                         |
| pg_statviz             | 0.9 / 1.2           | 1.2.1        | PG14-18；正式 RPM 从 PGDG 旧版切换至 Pigsty 1.2.1；SQL 版本 1.2；补齐 30 个 RPM |
| pg_textsearch          | 1.4.0               | 1.5.1        | PG17-18；RPM 采用 PGDG；DEB 由 Pigsty 提供                                      |
| pg_trickle             | 0.107.0             | 0.108.1      | PG18                                                                            |
| pg_turbovec            | 2.2.2               | 2.10.3       | PG14-18；2.x 保持 wire v8；从 1.x 升级需 REINDEX                                |
| pg_vault_tde           | 1.7.1               | 1.7.2        | PG17-18；EL9/10                                                                 |
| pgedge-15              | 15.19-1PGSTY        | 15.19-2PGSTY | PG15；内核版本不变；更新内置 Spock                                              |
| pgedge-16              | 16.15-1PGSTY        | 16.15-2PGSTY | PG16；内核版本不变；更新内置 Spock                                              |
| pgedge-17              | 17.11-1PGSTY        | 17.11-2PGSTY | PG17；内核版本不变；更新内置 Spock                                              |
| pgedge-18              | 18.6-1PGSTY         | 18.6-2PGSTY  | PG18；内核版本不变；更新内置 Spock                                              |
| pgextwlist             | 1.19                | 1.20         | PG14-18；RPM 配方更新；正式包采用 PGDG                                          |
| pggraph                | 1.2.0               | 1.2.1        | PG14-18；扩展名 graph；修正 DEB SQL 文件验收                                    |
| pgmqtt                 | 0.5.0               | 0.5.1        | PG14-18；需预加载；CDC 需 logical WAL                                           |
| pgrdf                  | 0.6.36              | 0.6.39       | PG14-18                                                                         |
| pgroonga               | 4.0.8               | 4.0.9        | PG14-18；EL8/9 与 PostGIS Raster 同后端共存限制仍在                             |
| pgs3                   | 0.1.1               | 0.1.1        | PG17-18；已有扩展首次正式全量入库；32 主包；alpha                               |
| pgsentinel             | 1.5.0               | 1.5.1        | PG14-18；配方更新；正式包采用 PGDG；移出重复 Pigsty 包                          |
| pgtde-18               | 18.4                | 18.6         | Percona 18.6.1；pg_tde 2.2.2                                                    |
| pgtde-18-contrib       | 18.4                | 18.6         | pg_stat_monitor 2.4.0；vector 0.8.6                                             |
| pgtelemetry            | -                   | 1.7          | PG14-18；纯 SQL；依赖 pg_stat_statements                                        |
| pgvector               | 0.8.6               | 0.8.7        | PG14-18；RPM 0.8.7 采用 PGDG；按约定移出 Pigsty 包                              |
| pgvectorscale          | 0.9.1               | 0.9.1        | PG14-18；扩展名 vectorscale；同版本重构建、订正目录旧标签                       |
| plpgsql_check          | 2.10.10             | 2.10.11      | PG14-18；配方更新；正式包采用 PGDG                                              |
| plphp                  | -                   | 2.6          | PG14-18；修正嵌入运行库依赖                                                     |
| plv8                   | 3.2.4               | 3.2.5        | PG14-18；修复 EL10 LTO 构建                                                     |
| polardb-17             | 17.10.1.0           | 17.11.1.0    | PG17.11；含配套扩展                                                             |
| rdf_fdw                | 2.7.0               | 3.0.0        | PG14-18；SQL 版本 3.0                                                           |
| rdkit                  | 202303.3 / 202503.6 | 202609.1     | PG14-18；EL9/10；EL8 保留 202303.3                                              |
| session_variable       | 3.5                 | 3.6          | PG14-18                                                                         |
| snowflake              | 2.6.0               | 2.6.0        | PG15-18；随 pgEdge 重构建；订正旧目录 2.5.0 标签                                |
| spock                  | 5.0.11              | 5.0.12       | PG15-18；随 pgEdge 内核分发；修复 DEB 文件归属冲突                              |
| supautils              | 3.4.3               | 3.4.4        | PG14-18                                                                         |
| timescaledb            | 2.30.1              | 2.30.2       | PG16-18；TSL；PG14 固定 2.19.3，PG15 固定 2.28.3                                |
| vgram                  | -                   | 1.0          | PG14-18                                                                         |
{.wide .expand}




## 2026-09-24 {.update date="2026-09-24"}

| 名称                 | 旧版本 | 新版本  | 备注                               |
|:---------------------|:-------|:--------|:-----------------------------------|
| biscuit              | 3.0.0  | 3.1.0   | PG16-18                            |
| ddlx                 | 0.30   | 0.31    | PG14-18；纯 SQL                    |
| documentdb           | 0.114  | 0.117   | PG15-18                            |
| ivorysql-18          | 5.4    | 5.6     | PG18.6 内核                        |
| jev                  | -      | 0.2.0   | PG14-17；PL/Python、TypeSafe       |
| kafgres              | -      | 0.1.0   | PG16；Kafka broker；ELv2           |
| log_fdw              | 1.4    | 1.5     | PG14-18                            |
| macavity             | -      | 0.1.0   | PG16-18；仅限测试                  |
| nominatim_fdw        | 2.1.0  | 2.2.0   | PG14-18；SQL 2.2                   |
| pg_circuit           | -      | 0.1.0   | PG16-18；需预加载                  |
| pg_curl              | 2.4.5  | 2.4.6   | PG14-18；SQL 2.4.1                 |
| pg_durable           | 0.2.3  | 0.2.8   | PG14-18                            |
| pg_fts               | 0.2.0  | 1.8.3   | PG17-18                            |
| pg_grammar_guard     | -      | 0.4.1   | PG14-18；依赖 pg_living_assertions |
| pg_lake              | 3.4.0  | 3.5.1   | PG16-18；SQL 3.5；EL9/10           |
| pg_living_assertions | -      | 0.4.2   | PG14-18；SQL 0.4.1                 |
| pg_local_cache       | 1.3.0  | 2.0.4   | PG14-18；需预加载                  |
| pg_profile           | 4.11   | 4.16    | PG14-18；纯 SQL                    |
| pg_search            | 0.25.2 | 0.25.9  | PG15-18；需预加载                  |
| pg_stat_monitor      | 2.3.2  | 2.4.0   | PG14-18；需预加载                  |
| pg_task              | 2.1.29 | 3.0.0   | PG14-18；需预加载                  |
| pg_trickle           | 0.81.0 | 0.107.0 | PG18；需 V2 迁移                   |
| pg_vault_tde         | 1.7.0  | 1.7.1   | PG17-18；升级前导出；EL9/10        |
| pgmq                 | 1.12.0 | 1.13.0  | PG14-18；纯 SQL                    |
| pgrdf                | 0.6.20 | 0.6.36  | PG14-18                            |
| plpgsql_check        | 2.10.4 | 2.10.10 | PG14-18                            |
| plprql               | 18.0.1 | 18.0.2  | PG14-18                            |
| psql_bm25s           | 0.4.13 | 0.4.14  | PG17-18                            |
| timescaledb          | 2.29.1 | 2.30.1  | PG16-18；TSL                       |
| ulak                 | 0.0.2  | 0.2.0   | PG14-18；需预加载                  |
| vectorize            | 0.26.2 | 0.27.1  | PG14-18；SQL 0.23.0；多行处理修复  |
| wrappers             | 0.6.2  | 0.6.3   | PG14-18                            |
{.wide .expand}




## 2026-08-14 {.update date="2026-08-14"}

| 名称              | 旧版本 | 新版本 | 备注                                                               |
|:------------------|:-------|:-------|:-------------------------------------------------------------------|
| asn1oid           | 1.6    | 1.6    | 许可证元数据：`GPL-3.0-or-later`；r2；PG14-18                      |
| emailaddr         | 0      | 0      | 许可证元数据：`LicenseRef-Upstream-No-License`；r3；PG14-18        |
| explain_ui        | 0.0.2  | 0.0.2  | 许可证元数据：`LicenseRef-Upstream-No-License`；r4；PG14-18        |
| numeral           | 1.3    | 1.3    | 许可证元数据：`GPL-2.0-or-later`；r6；PG14-18                      |
| oidc_validator    | 0.1.0  | 0.1.0  | Rust 模块；`LicenseRef-Upstream-No-License`；r2；PG18              |
| pg_failover_slots | 1.2.1  | 1.2.1  | 许可证元数据：`PostgreSQL`；r2；需预加载；PG14-18                  |
| pg_geohash        | 1.0    | 1.0    | 许可证元数据：`MIT`；r4；修复 SQL 文件名与目标 PG ABI；PG14-18     |
| pg_oidc_validator | 0.2    | 1.1.0  | PG18 OAuth 校验模块；新增 `discovery_url_override`；仅 EL10        |
| pg_relation_sql   | -      | 0.2.2  | 独立 SQL；不支持 `CREATE EXTENSION`；noarch；PG14-18               |
| pg_summarize      | 0.0.1  | 0.0.1  | 许可证元数据：`LicenseRef-Upstream-No-License`；r6；PG14-18        |
| pg_when           | 0.1.9  | 0.1.10 | GitHub/PGXN 同一发行版；上游 pgrx 0.18.1，打包使用 0.19.1；PG14-18 |
| pre_prepare       | 0.9    | 0.9    | 许可证元数据：`PostgreSQL`；r2；PG14-18                            |
| smlar             | 1.0    | 1.0    | 许可证元数据：`LicenseRef-Upstream-No-License`；r2；PG14-18        |
| unit              | 7.10   | 7.10   | 许可证元数据：`GPL-3.0-or-later`；r7；PG14-18                      |
{.wide .expand}




## 2026-08-12 {.update date="2026-08-12"}

| 名称           | 旧版本            | 新版本           | 备注                                                  |
|:---------------|:------------------|:-----------------|:------------------------------------------------------|
| biscuit        | 2.4.3             | 3.0.0            | PG16-18；2.x 索引需 REINDEX                           |
| cat_tools      | -                 | 0.3.0            | 纯 SQL；PG14-18                                       |
| citus          | 14.1.0            | 14.2.0           | 含 citus_columnar；PG16-18                            |
| pg_clickhouse  | 0.3.2             | 0.10.0           | PG14-18                                               |
| pg_describe    | -                 | 1.0.0            | PG17-18                                               |
| pg_disorder    | -                 | 0.1.0            | PG14-18                                               |
| pg_local_cache | -                 | 1.3.0            | PG14-18；需预加载；仅单主                             |
| pg_mentat      | -                 | 1.5.7            | PG14-18                                               |
| pg_policy      | -                 | 0.1.0            | 纯 SQL；PG14-18                                       |
| pg_rational    | 0.0.2             | 0.0.3            | PIGSTY；PG14-18                                       |
| pg_readme      | 0.7.0             | 0.7.1            | 目录 0.7.1；RPM 仍为 PGDG 0.7.0                       |
| pg_search      | 0.25.0            | 0.25.2           | PG15-18；pgrx 0.19.1；需预加载                        |
| pg_squeeze     | 1.9.2             | 1.9.4            | PGDG；PG14-18                                         |
| pg_statviz     | -                 | 0.9              | PGDG；PG14-16，另有 EL10 PG18；无 PG17；非默认包组    |
| pg_turbovec    | -                 | 1.29.0           | PG14-18；pgrx 0.19.1                                  |
| pg_uuid_v8     | 1.0.0             | 1.1.0            | PG14-18；含 1.0 至 1.1 升级脚本                       |
| pg_vault_tde   | -                 | 1.7.0            | PG17-18；仅 EL9/10；需预加载                          |
| pgbson         | 2.0.4             | 2.1.0            | RPM 包名 postgresbson；PG14-18                        |
| pgmnemo        | 0.15.0            | 0.16.1           | PG17-18                                               |
| plpgsql_check  | 2.10.3            | 2.10.4           | PG14-18                                               |
| plruby         | -                 | 2.5.0            | 含 jsonb_plruby、hstore_plruby、ltree_plruby；PG14-18 |
| polardb-17     | 17.10.1.0-1PIGSTY | 17.10.1.0-2PGSTY | 重构建；PG17                                          |
| polarstore     | 1.2.42-1PIGSTY    | 1.2.42-2PGSTY    | 重构建                                                |
| provsql        | 1.11.0            | 1.12.0           | PG14-18                                               |
| q3c            | 2.0.2             | 2.0.5            | PGDG；PIGSTY 仍为 2.0.2；PG14-18                      |
| timescaledb    | 2.29.0            | 2.29.1           | PG16-18                                               |
| vector         | 0.8.6             | 0.8.6            | PGDG 仓库刷新；PG14-18                                |
| zlog           | 1.2.18-1PIGSTY    | 1.2.18-2PGSTY    | 重构建                                                |
{.wide .expand}




## 2026-07-30 {.update date="2026-07-30"}

| 扩展名           | 旧版本     | 新版本     | 备注                                                            |
|:-----------------|:-----------|:-----------|:----------------------------------------------------------------|
| emaj             | -          | 5.0.0      | 包名改为 `e-maj`；Provides/Obsoletes `emaj`；r2                 |
| graph            | 0.1.8      | 1.0.0      | pggraph；PG14-18；pgrx 0.19.1                                   |
| nominatim_fdw    | 2.0.0      | 2.1.0      | PG14-18                                                         |
| numeral          | 1.3        | 1.3        | 包名改为 `postgresql-numeral`；Provides/Obsoletes `numeral`；r3 |
| pg_ai_query      | 0.1.1      | 0.1.1      | 仅 EL9/10（GCC 13/OpenSSL 3）；r2 尚未入库                      |
| pg_column_tetris | -          | 0.1.0      | 纯 SQL；PG14-18                                                 |
| pg_net           | 0.20.5     | 0.20.5     | EL8/9：0.9.2；EL10：0.20.5；r3 尚未入库                         |
| pg_partman       | 5.4.0      | 5.5.0      | PG14-18                                                         |
| pg_search        | 0.24.3     | 0.25.0     | PG15-18；pgrx 0.19.1；新增 pgvector/OpenBLAS 依赖               |
| pgcontext        | -          | 0.2.0      | PG17-18；pgrx 0.19.1；可选 pgvector 兼容桥                      |
| pgedge           | 18.4       | 18.4       | PG15-18 ABI 修复；r2 尚未入库                                   |
| pgmnemo          | 0.13.0     | 0.15.0     | PG17-18；依赖 pgvector >= 0.7.0                                 |
| pgmp             | -          | 1.0.6      | PG14-18；依赖 GMP                                               |
| pgpcre           | 0.20190509 | 0.20190509 | 仅 EL8/9；r2 尚未入库                                           |
| pgwasm           | -          | 0.1.0      | PG14-18                                                         |
| plpgsql_check    | 2.10.1     | 2.10.3     | PG14-18；预加载改为可选                                         |
| postbis          | -          | 1.0        | PG14-18 兼容补丁；r2                                            |
| qdgc             | -          | 0.1.0      | PG14-18；包含 qdgc_postgis                                      |
| rdf_fdw          | 2.6.0      | 2.7.0      | PG14-18                                                         |
| timescaledb      | 2.28.3     | 2.29.0     | PG16-18                                                         |
| uri              | 1.20251029 | 1.20251029 | 包名改为 `pguri`；Provides/Obsoletes `pg_uri`；r2               |
| vector           | 0.8.5      | 0.8.6      | PG14-18；0.8.6 尚未入库                                         |
{.wide .expand}




## 2026-07-24 {.update date="2026-07-24"}

本批次记录 2026-07-07 至 2026-07-24 期间的扩展变化，包括新增扩展、版本升级、Rust/pgrx 重构建，以及软件包矩阵缺口修复。版本未变化的条目表示打包或覆盖范围发生变化；包版本与 SQL 扩展版本不同时，仅在必要处注明。

| 扩展名                  | 旧版本   | 新版本   | 备注                                        |
|:------------------------|:---------|:---------|:--------------------------------------------|
| argm                    | -        | 1.1.1    | PG14-18                                     |
| cron_utils              | -        | 0.1.0    | 纯 SQL；PG14-18                             |
| fbsql                   | -        | 0.1.0    | 依赖 PL/R；PG16-18                          |
| oidc_validator          | -        | 0.1.0    | Rust OIDC；PG18                             |
| online_advisor          | -        | 1.0      | PG14-18                                     |
| pg_cjk_parser           | -        | 0.1.0    | PG14-18                                     |
| pg_extension_base       | -        | 3.4      | pg_lake 3.4；PG16-18；RPM 仅 EL9/10         |
| pg_extension_updater    | -        | 3.4      | pg_lake 3.4；PG16-18；RPM 仅 EL9/10         |
| pg_fts                  | -        | 0.2.0    | PG17-18                                     |
| pg_jieba                | -        | 1.1.0    | 包 2.0.1；SQL 1.1.0；PG14-18                |
| pg_kpart                | -        | 1.0      | PG14-18                                     |
| pg_lake                 | -        | 3.4      | pg_lake 3.4；PG16-18；RPM 仅 EL9/10         |
| pg_lake_copy            | -        | 3.4      | pg_lake 3.4；PG16-18；RPM 仅 EL9/10         |
| pg_lake_engine          | -        | 3.4      | pg_lake 3.4；PG16-18；RPM 仅 EL9/10         |
| pg_lake_iceberg         | -        | 3.4      | pg_lake 3.4；PG16-18；RPM 仅 EL9/10         |
| pg_lake_table           | -        | 3.4      | pg_lake 3.4；PG16-18；RPM 仅 EL9/10         |
| pg_map                  | -        | 3.4      | pg_lake 3.4；PG16-18；RPM 仅 EL9/10         |
| pg_oidc_validator       | -        | 0.2      | Percona OIDC；PG18；DEB 全平台，RPM 仅 EL10 |
| pg_roast                | -        | 1.0      | PG14-18                                     |
| pg_tiktoken_c           | -        | 1.1      | PG14-18                                     |
| pgfr_analyze            | -        | 2.29.2   | pg_flight_recorder；PG15-18                 |
| pgfr_record             | -        | 2.29.2   | pg_flight_recorder；PG15-18                 |
| pgmemento               | -        | 0.7.4    | 纯 SQL；PG14-18                             |
| pgmonitor               | -        | 2.2.0    | PG14-18                                     |
| pgsqlmock               | -        | 1.0.1    | PG14-18                                     |
| plx                     | -        | 1.3.1    | PG14-18                                     |
| anon                    | 3.1.1    | 3.1.3    | pgrx 0.19.1；PG14-18                        |
| block_copy_command      | 0.1.5    | 0.1.5    | pgrx 0.19.1；PG14-18                        |
| convert                 | 0.1.0    | 0.1.0    | pgrx 0.19.1；PG14-18                        |
| etcd_fdw                | 0.0.1    | 0.0.1    | pgrx 0.19.1；PG14-18                        |
| explain_ui              | 0.0.2    | 0.0.2    | pgrx 0.19.1；PG14-18                        |
| graph                   | 0.1.7    | 0.1.8    | pgrx 0.19.1；PG14-18                        |
| jsonschema              | 0.1.9    | 0.1.9    | pgrx 0.19.1；PG14-18                        |
| pg_base58               | 0.0.1    | 0.0.1    | pgrx 0.19.1；PG14-18                        |
| pg_bestmatch            | 0.0.2    | 0.0.2    | pgrx 0.19.1；PG14-18                        |
| pg_cardano              | 1.2.0    | 1.2.0    | pgrx 0.19.1；PG15-18                        |
| pg_command_fw           | 0.1.0    | 0.1.0    | pgrx 0.19.1；PG15-18                        |
| pg_durable              | 0.2.2    | 0.2.3    | pgrx 0.19.1；PG14-18                        |
| pg_enigma               | 0.5.0    | 0.5.0    | pgrx 0.19.1；PG14-18                        |
| pg_eviltransform        | 0.0.2    | 0.0.4    | pgrx 0.19.1；PG14-18                        |
| pg_graphql              | 1.6.1    | 1.6.1    | pgrx 0.19.1；PG14-18                        |
| pg_idkit                | 0.4.0    | 0.4.0    | pgrx 0.19.1；PG14-18                        |
| pg_jsonschema           | 0.3.4    | 0.3.4    | pgrx 0.19.1；PG14-18                        |
| pg_kazsearch            | 2.2.0    | 2.3.0    | pgrx 0.19.1；PG16-18                        |
| pg_later                | 0.4.0    | 0.4.0    | pgrx 0.19.1；PG14-18                        |
| pg_mooncake             | 0.2.0    | 0.2.0    | pgrx 0.19.1；PG14-18                        |
| pg_parquet              | 0.5.1    | 0.5.1    | pgrx 0.19.1；PG14-18                        |
| pg_pinyin               | 0.0.4    | 0.0.5    | pgrx 0.19.1；PG14-18                        |
| pg_polyline             | 0.0.1    | 0.0.1    | pgrx 0.19.1；PG14-18                        |
| pg_render               | 0.1.3    | 0.1.3    | pgrx 0.19.1；PG14-18                        |
| pg_rrf                  | 0.0.3    | 0.0.3    | pgrx 0.19.1；PG14-18                        |
| pg_search               | 0.24.0   | 0.24.3   | pgrx 0.19.1；PG15-18                        |
| pg_session_jwt          | 0.5.0    | 0.5.0    | pgrx 0.19.1；PG14-18                        |
| pg_smtp_client          | 0.2.1    | 0.2.1    | pgrx 0.19.1；PG14-18                        |
| pg_strict               | 1.0.5    | 1.0.5    | pgrx 0.19.1；PG14-18                        |
| pg_summarize            | 0.0.1    | 0.0.1    | pgrx 0.19.1；PG14-18                        |
| pg_tiktoken             | 0.0.1    | 0.0.1    | pgrx 0.19.1；PG14-18                        |
| pg_tokenizer            | 0.1.1    | 0.1.1    | pgrx 0.19.1；PG14-18                        |
| pg_trickle              | 0.81.0   | 0.81.0   | pgrx 0.19.1；PG18                           |
| pg_when                 | 0.1.9    | 0.1.9    | pgrx 0.19.1；PG14-18                        |
| pgdd                    | 0.6.1    | 0.6.1    | pgrx 0.19.1；PG14-18                        |
| pglinter                | 2.0.0    | 2.0.0    | pgrx 0.19.1；PG14-18                        |
| pglite_fusion           | 0.0.6    | 0.0.6    | pgrx 0.19.1；PG14-18                        |
| pgmqtt                  | 0.3.0    | 0.4.1    | pgrx 0.19.1；PG14-18                        |
| pgrdf                   | 0.6.4    | 0.6.20   | pgrx 0.19.1；PG14-18                        |
| pgsmcrypto              | 0.1.1    | 0.1.1    | pgrx 0.19.1；PG14-18                        |
| pgx_ulid                | 0.2.3    | 0.2.3    | pgrx 0.19.1；PG14-18                        |
| plprql                  | 18.0.1   | 18.0.1   | pgrx 0.19.1；PG14-18                        |
| timescaledb_toolkit     | 1.23.0   | 1.23.0   | pgrx 0.19.1；PG15-18                        |
| typeid                  | 0.3.0    | 0.3.0    | pgrx 0.19.1；PG14-18                        |
| tzf                     | 0.3.0    | 0.3.0    | pgrx 0.19.1；PG14-18                        |
| vchord                  | 1.1.1    | 1.1.1    | pgrx 0.19.1；PG14-18                        |
| vchord_bm25             | 0.3.0    | 0.3.0    | pgrx 0.19.1；PG14-18                        |
| vectorize               | 0.26.2   | 0.26.2   | pgrx 0.19.1；PG14-18                        |
| vectorscale             | 0.9.0    | 0.9.0    | pgrx 0.19.1；PG14-18                        |
| wrappers                | 0.6.1    | 0.6.2    | pgrx 0.19.1；PG14-18                        |
| age                     | 1.7.0    | 1.8.0    | PG18：1.8.0-rc0；PG17：1.7.0                |
| babelfishpg_tsql        | 5.5.0    | 5.4.0    | 目录修正为 5.4.0；PG17-18                   |
| biscuit                 | 2.4.1    | 2.4.3    | 包 2.4.3；SQL 2.4.1；PG16-18                |
| decoderbufs             | 3.5.0    | 3.6.0    | DEB 3.6.0；RPM 3.5.0；PG14-18               |
| documentdb              | 0.113    | 0.114    | PG15-18；16 平台                            |
| documentdb_core         | 0.113    | 0.114    | PG15-18；16 平台                            |
| documentdb_distributed  | 0.113    | 0.114    | PG15-18；16 平台                            |
| documentdb_extended_rum | 0.113    | 0.114    | PG15-18；16 平台                            |
| http                    | 1.7.1    | 1.7.2    | PG14-18                                     |
| jdbc_fdw                | 0.4.0    | 0.5.0    | 包 0.5.0；SQL 1.2；PG14-18；16 平台         |
| nominatim_fdw           | 1.3      | 2.0.0    | PG14-18；16 平台                            |
| odbc_fdw                | 0.5.1    | 0.6.1    | 包 0.6.1；SQL 0.5.2；PG14-18                |
| ogr_fdw                 | 1.1.8    | 1.1.9    | PG14-18                                     |
| pg_csv                  | 1.0.1    | 1.0.2    | +RPM；包 1.0.2；SQL 1.0.1；PG14-18          |
| pg_dbms_errlog          | 2.2      | 2.4      | PG14-18                                     |
| pg_ivm                  | 1.14     | 1.15     | PG14-18                                     |
| pg_net                  | 0.20.3   | 0.20.5   | 包 0.20.5；SQL 0.20.4；PG14-18；RPM EL10    |
| pg_rewrite              | 2.0.0    | 2.2      | PG14-18                                     |
| pg_statement_rollback   | 1.5      | 1.6      | PG14-18                                     |
| pg_tde                  | 2.1      | 2.2      | Percona；PG17-18                            |
| pgnodemx                | 1.7      | 2.0.1    | 包 2.0.1；SQL 2.0；PG14-18；cgroup 安全     |
| pgauditlogtofile        | 1.8.4    | 1.8.5    | PG14-18                                     |
| pgbson                  | 2.0.2    | 2.0.4    | 包 2.0.4；SQL 2.0；PG14-18                  |
| pgclone                 | 4.3.2    | 4.4.2    | PG14-18                                     |
| pgextwlist              | 1.19     | 1.20     | PG14-18                                     |
| pgmnemo                 | 0.12.1   | 0.13.0   | PG17-18                                     |
| pgmq                    | 1.11.1   | 1.12.0   | PG14-18                                     |
| pgsentinel              | 1.4.1    | 1.4.2    | RPM 1.4.2；DEB 1.4.0；U26 1.4.1；PG14-18    |
| plpgsql_check           | 2.9.2    | 2.10.1   | PG14-18                                     |
| plproxy                 | 2.11.0   | 2.12.0   | PG14-18                                     |
| powa                    | 5.1.2    | 5.2.0    | DEB 5.2.0；RPM 5.1.0；PG14-18               |
| provsql                 | 1.10.0   | 1.11.0   | PG14-18                                     |
| re2                     | 0.3.0    | 0.4.1    | PG16-18                                     |
| snowflake               | 2.4      | 2.5.0    | pgEdge；PG15-18                             |
| spock                   | 5.0.6    | 5.0.10   | pgEdge；PG15-18                             |
| tdigest                 | 1.4.3    | 1.4.4    | PG14-18                                     |
| timescaledb             | 2.28.2   | 2.28.3   | PG15-18：2.28.3；PG14：2.19.3；6 个 EL      |
| vector                  | 0.8.4    | 0.8.5    | PG14-18                                     |
| babelfishpg_money       | 1.1.0    | 1.1.0    | Babelfish：+PG18                            |
| babelfishpg_tds         | 1.0.0    | 1.0.0    | Babelfish：+PG18                            |
| citus                   | 14.1.0   | 14.1.0   | Citus 13.0.0；EL10 双架构 RPM PG14          |
| dbt2                    | 0.61.7   | 0.61.7   | +DEB PG14-18；+EL8 双架构 RPM PG17-18       |
| decoder_raw             | 1.0      | 1.0      | EL10/D13；PG14-16；双架构                   |
| faker                   | 0.5.3    | 0.5.3    | +DEB PG14-18                                |
| gb18030_2022            | 1.0      | 1.0      | IvorySQL 5.4；PG18；16 平台                 |
| h3                      | 4.2.3    | 4.2.3    | EL8 x86_64 RPM PG17-18                      |
| hdfs_fdw                | 2.3.3    | 2.3.3    | +DEB PG14-18                                |
| hstore_pllua            | 2.0.12   | 2.0.12   | +RPM 6 个 EL PG14-18                        |
| hstore_plluau           | 2.0.12   | 2.0.12   | +RPM 6 个 EL PG14-18                        |
| hunspell_cs_cz          | 1.0      | 1.0      | hunspell 合包；10 词典；16 平台；PG14-18    |
| hunspell_de_de          | 1.0      | 1.0      | hunspell 合包；10 词典；16 平台；PG14-18    |
| hunspell_en_us          | 1.0      | 1.0      | hunspell 合包；10 词典；16 平台；PG14-18    |
| hunspell_fr             | 1.0      | 1.0      | hunspell 合包；10 词典；16 平台；PG14-18    |
| hunspell_ne_np          | 1.0      | 1.0      | hunspell 合包；10 词典；16 平台；PG14-18    |
| hunspell_nl_nl          | 1.0      | 1.0      | hunspell 合包；10 词典；16 平台；PG14-18    |
| hunspell_nn_no          | 1.0      | 1.0      | hunspell 合包；10 词典；16 平台；PG14-18    |
| hunspell_pt_pt          | 1.0      | 1.0      | 16 平台；pt_pt.stop 避免内核冲突            |
| hunspell_ru_ru          | 1.0      | 1.0      | hunspell 合包；10 词典；16 平台；PG14-18    |
| hunspell_ru_ru_aot      | 1.0      | 1.0      | hunspell 合包；10 词典；16 平台；PG14-18    |
| imgsmlr                 | 1.0      | 1.0      | EL10/D13；PG14-18；双架构                   |
| ivorysql_ora            | 1.0      | 1.0      | IvorySQL 5.4；PG18；16 平台                 |
| mobilitydb              | 1.3.0    | 1.3.0    | +RPM 6 个 EL PG14-18；+U22 DEB PG18         |
| mobilitydb_datagen      | 1.3.0    | 1.3.0    | 随 mobilitydb；+RPM 6 个 EL；+U22 DEB PG18  |
| omni                    | 0.2.14   | 0.2.14   | 20251108；EL10 PG14-18；EL8/9、D12/U22 PG18 |
| ora_btree_gin           | 1.0      | 1.0      | IvorySQL 5.4；PG18；16 平台                 |
| ora_btree_gist          | 1.0      | 1.0      | IvorySQL 5.4；PG18；16 平台                 |
| pg_dbms_job             | 2.0      | 2.0      | +DEB PG14-18                                |
| pg_dbms_lock            | 2.0      | 2.0      | +DEB PG14-18                                |
| pg_dbms_metadata        | 1.0.0    | 1.0.0    | +DEB PG14-18；+EL8 aarch64 RPM PG15         |
| pg_fact_loader          | 2.0.1    | 2.0.1    | U26 DEB PG14-18                             |
| pg_get_functiondef      | 1.0      | 1.0      | IvorySQL 5.4；PG18；16 平台                 |
| pg_strom                | 6.1      | 6.1      | pg_strom 3.5；EL10 x86_64 PG14              |
| pgautofailover          | 2.2      | 2.2      | 6 个 EL RPM：+PG18                          |
| pgbouncer_fdw           | 1.4.0    | 1.4.0    | +DEB PG14-18                                |
| pg_wait_sampling        | 1.1.11   | 1.1.11   | +RPM PG14-18；SQL 1.1                       |
| pgl_ddl_deploy          | 2.2.1    | 2.2.1    | +RPM PG14-18；+U26 DEB PG14-17              |
| pglogical_ticker        | 1.4.1    | 1.4.1    | 6 个 EL RPM PG14-17                         |
| pgmemcache              | 2.3.0    | 2.3.0    | EL8 aarch64 RPM PG14-15                     |
| pgml                    | 2.10.0   | 2.10.0   | EL10/D13/U26；PG14-17；双架构               |
| pgspider_ext            | 1.3.0    | 1.3.0    | +RPM PG14-18；兼容 PG18                     |
| plisql                  | 1.0      | 1.0      | IvorySQL 5.4；PG18；16 平台                 |
| pllua                   | 2.0.12   | 2.0.12   | 6 个 EL：+PG18；EL8 aarch64：+PG14-15       |
| rdkit                   | 202503.6 | 202503.6 | 202303.3；EL8/9、D12/U22；PG14-18           |
| sqlite_fdw              | 2.5.0    | 2.5.0    | RPM r3：+PG18、兼容 EL8 SQLite；PG14-18     |
| sslutils                | 1.4      | 1.4      | EL8 双架构 RPM PG18                         |
| wal2mongo               | 1.0.7    | 1.0.7    | +RPM PG14-18；兼容 PG17-18                  |
{.wide .expand}




## 2026-07-07 {.update date="2026-07-07"}

| 包名              | 旧版本     | 新版本     | 备注                |
|:------------------|:-----------|:-----------|:--------------------|
| polardb-17        | -          | 17.10.1.0  | PG 17               |
| agensgraph-17     | 2.16.0     | 2.17.0     | PG 17.10            |
| openhalodb-14     | 1.0-beta   | 1.0-2      | OpenHaloDB          |
| babelfish-17      | 5.4.0      | 5.4.0      | PG 17.7             |
| babelfish-18      | -          | 6.0.0      | PG 18.3             |
| pgedge-15         | -          | 15.18      | Spock 5.0.10        |
| pgedge-16         | -          | 16.14      | Spock 5.0.10        |
| pgedge-17         | 17.9       | 17.10      | Spock 5.0.10        |
| pgedge-18         | 18.3       | 18.4       | Spock 5.0.10        |
| orioledb-16       | 1.8-beta16 | 1.8-beta16 | PG 16               |
| orioledb-17       | 1.8-beta16 | 1.8-beta16 | PG 17               |
| orioledb-18       | 1.8-beta16 | 1.8-beta16 | PG 18               |
| ivorysql-18       | -          | 5.4        | PG 18               |
| cloudberry        | 2.1.0-2    | 2.1.0-3    | /usr/cloudberry     |
| cloudberry-backup | 2.1.0-2    | 2.1.0-3    | /usr/cloudberry/bin |
| cloudberry-pxf    | 2.1.0-2    | 2.1.0-3    | /usr/cloudberry-pxf |
{.wide .expand}




## 2026-07-01 {.update date="2026-07-01"}

| 包名          | 旧版本   | 新版本  | 备注                        |
|:--------------|:---------|:--------|:----------------------------|
| timescaledb   | 2.28.0   | 2.28.2  | PG 15-18                    |
| documentdb    | 0.112    | 0.113   | PG 15-18                    |
| citus         | 14.0.0-4 | 14.1.0  | PG 16-18                    |
| pgvector      | 0.8.3    | 0.8.4   | PG 14-18                    |
| plpgsql_check | 2.9.1    | 2.9.2   | PG 14-18                    |
| roaringbitmap | 1.1.0    | 1.2.0-2 | PG 14-18，llvm-lto 打包修复 |
| biscuit       | 2.3.0    | 2.4.1   | PG 16-18                    |
| pgmnemo       | 0.8.3    | 0.12.1  | PG 14-18                    |
| rdf_fdw       | 2.5.0    | 2.6.0   | PG 14-18，libcurl 兼容补丁  |
{.wide .expand}




## 2026-06-18 {.update date="2026-06-18"}

更新 Rust 扩展 pgrx 版本到 0.18.1

| 包名                | 旧版本     | 新版本     | 备注                                 |
|:--------------------|:-----------|:-----------|:-------------------------------------|
| timescaledb         | 2.27.2     | 2.28.0     | PG 15-18                             |
| timeseries          | 0.2.0      | 0.2.1      | PG 14-18                             |
| documentdb          | 0.110      | 0.112      | PG 15-18                             |
| pg_clickhouse       | 0.3.1      | 0.3.2      | PG 14-18                             |
| biscuit             | 2.2.2      | 2.3.0      | PG 16-18                             |
| provsql             | 1.9.0      | 1.10.0     | PG 14-18                             |
| toastinfo           | 1.6        | 1.7        | PG 14-18，仅 RPM                     |
| pgfincore           | 1.3.1      | 1.4.0      | PG 14-18，仅 RPM                     |
| pg_http             | 1.7.0      | 1.7.1      | PG 14-18，RPM 包名改为 pgsql_http_$v |
| pg_gzip             | 1.0.0      | 1.1.0      | PG 14-18，RPM 包名改为 pgsql_gzip_$v |
| age                 | 1.7.0      | 1.7.0      | PG 17-18，RPM 包名改为 age_$v        |
| orioledb            | 1.7-beta15 | 1.8-beta16 | 为 PG 16、17、18 构建                |
| etcd_fdw            | 0.0.0      | 0.0.1      | PG 14-18，pgrx 0.18.1                |
| pg_anon             | 3.0.13     | 3.1.1      | PG 14-18，pgrx 0.18.1                |
| pg_graphql          | 1.5.12     | 1.6.1      | PG 14-18，pgrx 0.18.1                |
| pg_kazsearch        | 2.0.0      | 2.2.0      | PG 16-18，pgrx 0.18.1                |
| pg_session_jwt      | 0.4.0      | 0.5.0      | PG 14-18，pgrx 0.18.1                |
| pg_tzf              | 0.2.4      | 0.3.0      | PG 14-18，pgrx 0.18.1                |
| pg_vectorize        | 0.26.1     | 0.26.2     | PG 14-18，pgrx 0.18.1                |
| pglinter            | 1.1.2      | 2.0.0      | PG 14-18，pgrx 0.18.1                |
| pgmqtt              | 0.1.0      | 0.3.0      | PG 14-18，pgrx 0.18.1                |
| timescaledb_toolkit | 1.22.0     | 1.23.0     | PG 15-18，pgrx 0.18.1                |
| wrappers            | 0.6.0      | 0.6.1      | PG 14-18，pgrx 0.18.1                |
| pgrdf               | 0.5.0      | 0.6.4      | PG 14-17，pgrx 0.18.1                |
| pg_ducklake         | -          | 1.0.0      | 新增，PG 14-18                       |
| pg_mockable         | -          | 1.1.0      | 新增，PG 14-18                       |
| pg_stat_backtrace   | -          | 1.0.0      | 新增，PG 14-18，libunwind            |
| db2fce              | -          | 0.0.17     | 新增，PG 14-18                       |
| pgvector            | 0.8.2      | 0.8.3      | PG 14-18                             |
{.wide .expand}




## 2026-06-12 {.update date="2026-06-12"}

补充了 Ubuntu 26.04 Resolute 的大部分扩展内核包

| 包名           | 旧版本 | 新版本 | 备注                          |
|:---------------|:-------|:-------|:------------------------------|
| firebird_fdw   | 1.4.1  | 1.4.2  | PG 14-18                      |
| pg_background  | 1.9.2  | 2.0    | PG 14-18                      |
| pg_clickhouse  | 0.3.0  | 0.3.1  | PG 14-18                      |
| pg_dirtyread   | 2.7    | 2.8    | PG 14-18，仅 RPM              |
| pg_net         | 0.20.2 | 0.20.3 | PG 14-18，仅 EL10             |
| pg_search      | 0.23.1 | 0.24.0 | PG 15-18                      |
| pg_stat_ch     | 0.3.6  | 0.3.6  | PG 16-18，仅 EL9/EL10，重建   |
| pg_trickle     | 0.40.0 | 0.81.0 | 仅 PG 18                      |
| plpgsql_check  | 2.9.0  | 2.9.1  | PG 14-18                      |
| provsql        | 1.8.0  | 1.9.0  | PG 14-18                      |
| re2            | 0.1.1  | 0.3.0  | PG 16-18                      |
| storage_engine | 2.3.0  | 2.4.0  | PG 15-18                      |
| timescaledb    | 2.27.0 | 2.27.2 | PG 15-18                      |
| toastinfo      | 1.5    | 1.6    | PG 14-18，仅 RPM              |
| pggraph        | 0.1.5  | 0.1.7  | PG 14-18                      |
| pgmnemo        | 0.7.2  | 0.8.3  | PG 14-18                      |
| pgsql_tweaks   | 1.0.2  | 1.0.3  | PG 14-18                      |
| pg_orca        | -      | 1.0.0  | 新增，仅 PG 18                |
| pg_projection  | -      | 1.0.0  | 新增，PG 14-18                |
| pg_sorted_heap | -      | 0.14.0 | 新增，PG 16-18                |
| pg_stl         | -      | 1.0.0  | 新增，PG 16-18                |
| pg_uuid_v8     | -      | 1.0.0  | 新增，PG 14-18                |
| pg_pinyin      | -      | 0.0.4  | 新增，PG 14-18                |
| pg_task        | -      | 2.1.29 | 新增，PG 14-18，pcre2grep fix |
| pg_extra_time  | -      | 2.1.0  | 新增，PG 14-18                |
| fsm_core       | -      | 1.1.0  | 新增，PG 15-18                |
{.wide .expand}




## 2026-05-15 {.update date="2026-05-15"}

| 包名           | 旧版本 | 新版本 | 备注                                      |
|:---------------|:-------|:-------|:------------------------------------------|
| psql_bm25s     | -      | 0.4.13 | 新增 BM25 词法检索扩展，PG 17-18          |
| timescaledb    | 2.26.4 | 2.27.0 | TimescaleDB TSL 小版本更新，PG 15-18      |
| pg_textsearch  | 1.1.0  | 1.2.0  | Timescale BM25 全文搜索扩展更新，PG 17-18 |
| pgclone        | 4.0.0  | 4.3.2  | PGXN 更新，PG 14-18                       |
| storage_engine | 1.3.4  | 2.3.0  | PGXN 2.x 更新，PG 15-18                   |
| pg_clickhouse  | 0.2.0  | 0.3.0  | PGXN 更新，ClickHouse 查询集成            |
| provsql        | 1.2.3  | 1.4.0  | PGXN 更新，数据溯源与不确定性管理引擎     |
{.wide .expand}




## 2026-05-01 {.update date="2026-05-01"}

| 包名             | 旧版本 | 新版本 | 备注                                                  |
|:-----------------|:-------|:-------|:------------------------------------------------------|
| pg_pathcheck     | -      | 0.9.1  | 新增，PG 17-18，需通过 shared_preload_libraries 加载  |
| pg_bikram_sambat | -      | 0.1.0  | 新增，尼泊尔 Bikram Sambat 日期类型与 AD/BS 转换函数  |
| timescaledb      | 2.26.3 | 2.26.4 | TimescaleDB TSL 小版本更新                            |
| storage_engine   | 1.2.3  | 1.3.4  | PGXN 更新，列式/行压缩 table access method            |
| pgproto          | 0.3.3  | 0.5.0  | PGXN 更新，原生 Protobuf 支持                         |
| pg_savior        | 0.0.1  | 0.1.0  | 高风险 DDL/DML 防护 hook，需 preload 或 LOAD          |
| pg_textsearch    | 1.0.0  | 1.1.0  | Timescale BM25 全文搜索扩展更新，PG 17-18，需 preload |
| pg_trickle       | 0.31.0 | 0.40.0 | Rust/pgrx 更新，仅支持 PG 18                          |
{.wide .expand}




## 2026-04-25 {.update date="2026-04-25"}

| 包名           | 旧版本 | 新版本 | 备注                        |
|:---------------|:-------|:-------|:----------------------------|
| documentdb     | 0.109  | 0.110  | 升级到上游版本，PG 15-18    |
| pg_trickle     | 0.20.0 | 0.31.0 | 升级，仅 PG 18，pgrx 0.18.0 |
| pg_search      | 0.23.0 | 0.23.1 | 升级，PG 15-18，pgrx 0.18.0 |
| pg_ivm         | 1.13   | 1.14   | 升级，PG 14-18              |
| prefix         | 1.2.10 | 1.2.11 | 升级，PG 14-18，PGDG        |
| credcheck      | 4.6    | 4.7    | 升级，PG 14-18，PGDG        |
| pg_dbms_job    | 1.5    | 2.0    | 升级，PG 14-18，PGDG        |
| storage_engine | 1.0.7  | 1.2.3  | 升级，PG 14-18              |
| pgmq           | 1.11.0 | 1.11.1 | 升级，PG 14-18              |
| parray_gin     | 1.4.0  | 1.5.0  | 升级，PG 14-18              |
| rdf_fdw        | 2.4.0  | 2.5.0  | 升级，PG 14-18              |
| pg_accumulator | -      | 1.1.3  | 新增，PG 14-18              |
{.wide .expand}




## 2026-04-19 {.update date="2026-04-19"}

| 包名              | 旧版本 | 新版本  | 备注                                           |
|:------------------|:-------|:--------|:-----------------------------------------------|
| cloudberry        | 2.0.0  | 2.1.0-2 | 升级到 2.1.0，release 2 修复 initdb errno 问题 |
| cloudberry-backup | -      | 2.1.0-2 | 新增 Cloudberry 备份工具包                     |
| cloudberry-pxf    | -      | 2.1.0-2 | 新增 Cloudberry PXF 包                         |
| re2               | -      | 0.1.1   | 新增，PG 16-18                                 |
| storage_engine    | -      | 1.0.7   | 新增，PG 14-18                                 |
| ulak              | -      | 0.0.2   | 新增，PG 14-18                                 |
| orioledb          | beta14 | beta15  | 配套 OriolePG 17.18                            |
| oriolepg          | 17.16  | 17.18   | 内核补丁集更新                                 |
| pg_clickhouse     | 0.1.10 | 0.2.0   |                                                |
| pg_search         | 0.22.6 | 0.23.0  |                                                |
| pg_stat_ch        | 0.3.4  | 0.3.6   | 仅支持 EL9+                                    |
| pg_trickle        | 0.17.0 | 0.20.0  | 仅支持 PG 18                                   |
| pgclone           | 3.6.0  | 4.0.0   |                                                |
| pgproto           | 0.2.4  | 0.3.3   |                                                |
| pgxicor           | 0.1.0  | 0.1.1   |                                                |
| timescaledb       | 2.26.2 | 2.26.3  |                                                |
{.wide .expand}




## 2026-04-14 {.update date="2026-04-14"}

| 包名               | 旧版本 | 新版本   | 备注                                       |
|:-------------------|:-------|:---------|:-------------------------------------------|
| block_copy_command | -      | 0.1.5    | 新增，PG 14-18，Rust/pgrx 0.17.0           |
| pg_kazsearch       | -      | 2.0.0    | 新增，PG 16-18，Rust/pgrx 0.17.0           |
| pg_rrf             | -      | 0.0.3    | 新增，PG 14-17，Rust/pgrx 0.16.1 -> 0.17.0 |
| pgmqtt             | -      | 0.1.0    | 新增，PG 14-18，Rust/pgrx 0.16.1 -> 0.17.0 |
| pg_when            | -      | 0.1.9    | 新增，PG 14-18，Rust/pgrx 0.17.0           |
| provsql            | -      | 1.2.3    | 新增，PG 14-18                             |
| pg_isok            | -      | 1.4.1    | 新增，PG 14-18                             |
| pg_byteamagic      | -      | 0.2.4    | 新增，PG 14-18                             |
| logical_ddl        | -      | 0.1.0    | 新增，PG 14-18                             |
| datasketches       | -      | 1.7.0    | 新增，PG 14-18                             |
| pg_text_semver     | -      | 1.2.1    | 新增，PG 14-18                             |
| external_file      | -      | 1.2      | 新增，PG 14-18                             |
| pg_query_rewrite   | -      | 0.0.5    | 新增，PG 14-18                             |
| pghydro            | -      | 6.6      | 新增，PG 14-18                             |
| pg_datasentinel    | -      | 1.0      | 新增，PG 15-18                             |
| onesparse          | -      | 1.0.0    | 新增，仅 PG 18                             |
| rdkit              | -      | 202503.6 | 新增，PG 14-18                             |
| pg_dispatch        | -      | 0.1.5    | 新增，PG 14-18                             |
| pg_fsql            | -      | 1.1.0    | 新增，PG 14-18                             |
| pg_liquid          | -      | 0.1.7    | 新增，PG 14-18                             |
| pg_regresql        | -      | 2.0.0    | 新增，PG 14-18                             |
| pg_slug_gen        | -      | 1.0.0    | 新增，PG 15-18                             |
| pg_stat_ch         | -      | 0.3.4    | 新增，PG 16-18                             |
| pg_variables       | -      | 1.2.5    | 新增，PG 14-18                             |
| pgcalendar         | -      | 1.1.0    | 新增，PG 14-18                             |
| pgclone            | -      | 3.6.0    | 新增，PG 14-18                             |
| pgelog             | -      | 1.0.2    | 新增，PG 14-18                             |
| pglock             | -      | 1.0.0    | 新增，PG 14-18                             |
| pgproto            | -      | 0.2.4    | 新增，PG 14-18                             |
| postgresbson       | -      | 2.0.2    | 新增，PG 14-18                             |
| rdf_fdw            | -      | 2.4.0    | 新增，PG 14-18                             |
| parray_gin         | -      | 1.4.0    | 新增，PG 14-18                             |
| timescaledb        | 2.25.2 | 2.26.2   | 升级                                       |
| pg_ivm             | 1.13   | 1.14     | 升级                                       |
| system_stats       | 3.2    | 4.0      | 升级                                       |
| nominatim_fdw      | 1.1.0  | 1.2      | 升级                                       |
| pg_textsearch      | 0.5.0  | 1.0.0    | 升级                                       |
| pg_clickhouse      | 0.1.5  | 0.1.10   | 升级                                       |
| pg_search          | 0.22.2 | 0.22.6   | 升级                                       |
| pg_store_plans     | 1.9    | 1.10     | 升级                                       |
| pg_tzf             | 0.2.3  | 0.2.4    | 升级，Rust/pgrx 0.17.0                     |
| pg_anon            | 3.0.1  | 3.0.13   | 升级，Rust/pgrx 0.16.1 -> 0.17.0           |
| pg_cardano         | 1.1.1  | 1.2.0    | 升级，Rust/pgrx 0.17.0                     |
| pg_strict          | 1.0.3  | 1.0.5    | 升级，Rust/pgrx 0.16.1 -> 0.17.0           |
| pg_vectorize       | 0.26.0 | 0.26.1   | 升级，Rust/pgrx 0.16.1 -> 0.17.0           |
| pglinter           | 1.1.1  | 1.1.2    | 升级，Rust/pgrx 0.16.1 -> 0.17.0           |
| pgx_ulid           | 0.2.2  | 0.2.3    | 升级，Rust/pgrx 0.17.0                     |
| wrappers           | 0.5.7  | 0.6.0    | 升级，Rust/pgrx 0.16.1 -> 0.17.0           |
| pg_trickle         | 0.16.0 | 0.17.0   | 升级，Rust/pgrx 0.17.0                     |
| supautils          | 3.1.0  | 3.2.1    | 升级                                       |
| ddl_historization  | 0.0.7  | 0.2      | 升级                                       |
| pg_incremental     | 1.4.1  | 1.5.0    | 升级                                       |
| pg_failover_slots  | 1.2.0  | 1.2.1    | 升级                                       |
| plv8               | 3.2.4  | 3.2.4-2  | fix el10 build                             |
| PolarDB            | 15.15  | 17.9.1.0 | PG 15 -> 17                                |
{.wide .expand}




## 2026-03-21 {.update date="2026-03-21"}

| 包名               | 旧版本  | 新版本    | 备注       |
|:-------------------|:--------|:----------|:-----------|
| pg_search          | 0.21.12 | 0.22.2    |            |
| pgsentinel         | 1.4.0   | 1.4.1     | 仅更新 rpm |
| pg_track_optimizer | 0.9.1   | 0.9.2     |            |
| pgcollection       | 1.0.0   | 2.0.0     |            |
| pg_ttl_index       | 2.0.0   | 3.0.0     |            |
| pg_clickhouse      | 0.1.4   | 0.1.5     |            |
| pdu                |         | 3.0.25.12 | 新增       |
| pgdog              |         | 0.1.32    | 新增       |
{.wide .expand}




## 2026-03-05 {.update date="2026-03-05"}

| 包名             | 旧版本 | 新版本  | 备注                          |
|:-----------------|:-------|:--------|:------------------------------|
| timescaledb      | 2.25.1 | 2.25.2  |                               |
| vchord           | 1.1.0  | 1.1.1   | 新增 clang 构建依赖，修复错误 |
| aggs_for_vecs    | 1.4.0  | 1.4.1   |                               |
| pg_search        | 0.21.9 | 0.21.12 |                               |
| pg_pinyin        | -      | 0.0.2   | 新增扩展                      |
| pg_eviltransform | -      | 0.0.2   | 新增扩展                      |
| pg_qos           | -      | 1.0.0   | 新增扩展，QoS 资源治理        |
{.wide .expand}




## 2026-02-27 {.update date="2026-02-27"}

| 包名              | 旧版本   | 新版本   | 备注                         |
|:------------------|:---------|:---------|:-----------------------------|
| timescaledb       | 2.25.0   | 2.25.1   |                              |
| citus             | 14.0.0-3 | 14.0.0-4 | 使用最新官方版本重新构建     |
| age               | 1.7.0    | 1.7.0    | 新增 PG 17 的 1.7.0 版本支持 |
| pgmq              | 1.10.0   | 1.10.1   | 当前没有该扩展包             |
| pg_search         | 0.21.7   | 0.21.9   | 直接下载使用                 |
| oriolepg          | 17.11    | 17.16    | OriolePG 内核更新            |
| orioledb          | beta12   | beta14   | 配套 OriolePG 17.16          |
| openhalo          | 14.10    | 1.0      | 更新并重命名，14.18          |
| pgedge            | -        | 17.9     | 新增多主边缘分布式内核       |
| spock             | -        | 5.0.5    | 新增，pgEdge 核心扩展        |
| lolor             | -        | 1.2.2    | 新增，pgEdge 核心扩展        |
| snowflake         | -        | 2.4      | 新增，pgEdge 核心扩展        |
| cloudberry        | -        | 2.0.0    | 新增包                       |
| babelfishpg       | -        | 5.5.0    | 新增 BabelfishPG 包组        |
| babelfish         | -        | 5.5.0    | 新增 Babelfish 兼容包        |
| antlr4-runtime413 | -        | 4.13     | 新增 Babelfish 依赖运行时    |
{.wide .expand}




## 2026-02-12 {.update date="2026-02-12"}

| 名称               | 旧版本       | 新版本       | 备注                     |
|:-------------------|:-------------|:-------------|:-------------------------|
| timescaledb        | 2.24.0       | 2.25.0       |                          |
| citus              | 14.0.0-2     | 14.0.0-3     | 官方正式 tag 发布        |
| pg_incremental     | 1.2.0        | 1.4.1        |                          |
| pg_bigm            | 1.2-20240606 | 1.2-20250903 |                          |
| pg_net             | 0.20.0       | 0.20.2       | el8/el9 libcurl 版本过低 |
| pgmq               | 1.9.0        | 1.10.0       | 修复依赖关系             |
| pg_textsearch      | 0.4.0        | 0.5.0        |                          |
| pljs               | 1.0.4        | 1.0.5        |                          |
| sslutils           | 1.4-1        | 1.4-2        | el8.pg18 无法编译        |
| table_version      | 1.11.0       | 1.11.1       |                          |
| supautils          | 3.0.2        | 3.1.0        |                          |
| pg_math            | 1.0          | 1.1.0        |                          |
| pgsentinel         | 1.3.1        | 1.4.0        |                          |
| pg_uri             | 1.20151224   | 1.20251029   |                          |
| pgcollection       | 1.1.0        | 1.1.1        | 补丁修复并发构建问题     |
| pg_uint128         | 1.1.1        | 1.2.0        |                          |
| pg_roaringbitmap   | 0.5.5        | 1.1.0        | 交由 PGDG                |
| plprql             | 18.0.0       | 18.0.1       |                          |
| pglinter           | 1.0.1        | 1.1.0        |                          |
| pg_jsonschema      | 0.3.3        | 0.3.4        |                          |
| pg_anon            | 2.5.1        | 3.0.1        |                          |
| vchord             | 1.0.0        | 1.1.0        | 更新至 pgrx 0.17.0       |
| pg_search          | 0.21.4       | 0.21.7       | 针对 el8 手工构建        |
| pg_graphql         | 1.5.12-1     | 1.5.12-2     | 切换至官方版本           |
| nominatim_fdw      |              | 1.1.0        | 新增，与 PGDG YUM 同步   |
| pg_utl_smtp        |              | 1.0.0        | 新增，与 PGDG YUM 同步   |
| pg_strict          | -            | 1.0.2        | 新增 Rust 扩展           |
| pg_track_optimizer | -            | 0.9.1        | 新增扩展                 |
| pgmb               | -            | 1.0.0        | 新增扩展                 |
{.wide .expand}




## 2026-01-25 {.update date="2026-01-25"}

| 名称          | 旧版本         | 新版本         | 备注             |
|:--------------|:---------------|:---------------|:-----------------|
| age           | 1.6.0          | 1.7.0          | 仅 PG 18         |
| citus         | 14.0.0-1PIGSTY | 14.0.0-2PIGSTY | 官方分支正式发布 |
| pg_clickhouse | 0.1.2          | 0.1.3          |                  |
| pgmq          | 1.8.1          | 1.9.0          |                  |
| pg_search     | 0.21.2         | 0.21.4         |                  |
{.wide .expand}




## 2026-01-16 {.update date="2026-01-16"}

| 名称                    | 旧版本 | 新版本 | 备注                |
|-------------------------|--------|--------|---------------------|
| etcd_fdw                |        | 0.0.0  | 新增                |
| pg_ttl_index            |        | 0.1.0  | 新增                |
| citus                   | 13.2.0 | 14.0.0 | +pg18，预发布       |
| pg_search               | 0.20.5 | 0.21.2 | +pg18               |
| pg_clickhouse           | 0.1.0  | 0.1.2  |                     |
| pg_textsearch           | 0.1.0  | 0.4.0  |                     |
| pg_convert              | 0.0.5  | 0.1.0  |                     |
| pg_timeseries           | 0.1.8  | 0.2.0  |                     |
| biscuit                 | 2.0.1  | 2.2.2  |                     |
| pgmq                    | 1.8.0  | 1.8.1  |                     |
| documentdb              | 0.107  | 0.109  | +pg18，使用微软版本 |
| pg_bulkload             | 3.1.22 | 3.1.23 | +pg18               |
| age                     | 1.5.0  | 1.6.0  |                     |
| pgsentinel              | 1.3.0  | 1.3.1  |                     |
| pljs                    | -      | 1.0.4  | 新增                |
| pg_partman              | 5.3.1  | 5.4.0  | PGDG                |
| pgfincore               | -      | 1.3.1  | +pg18               |
| documentdb_extended_rum |        | 0.109  | 新增                |
| mobilitydb_datagen      |        | 1.3.0  | 新增                |
| rum                     |        | 1.3.15 | +pg18，新增         |
{.wide .expand}




## 2025-12-25 {.update date="2025-12-25"}

| 名称            | 旧版本   | 新版本   | 备注 |
|-----------------|----------|----------|------|
| `pg_duckdb`     | `1.1.0`  | `1.1.1`  |      |
| `pg_search`     | `0.20.4` | `0.20.5` |      |
| `vchord_bm25`   | `0.2.2`  | `0.3.0`  |      |
| `pg_semver`     | `0.40.0` | `0.41.0` |      |
| `pg_timeseries` | `0.1.7`  | `0.1.8`  |      |
{.wide .expand}




## 2025-12-16 {.update date="2025-12-16"}

| 名称                                                            | 旧版本    | 新版本    | 备注           |
|-----------------------------------------------------------------|-----------|-----------|----------------|
| [`pg_textsearch`](https://github.com/timescale/pg_textsearch)   | -         | `0.1.0`   | 新增扩展       |
| [`pg_clickhouse`](https://github.com/clickhouse/pg_clickhouse/) | -         | `0.1.0`   | 新增扩展       |
| [`pg_ai_query`](https://github.com/benodiwal/pg_ai_query)       | -         | `0.1.1`   | 新增扩展       |
| `timescaledb`                                                   | `2.23.1`  | `2.24.0`  |                |
| `pg_search`                                                     | `0.20.0`  | `0.20.4`  |                |
| `pg_duckdb`                                                     | `1.1.0-1` | `1.1.0-2` | 官方发布的版本 |
| `pg_biscuit`                                                    | `1.0`     | `2.0.1`   | 切换至新仓库   |
| `pg_convert`                                                    | `0.0.4`   | `0.0.5`   | 移除 pg13 支持 |
| `pgdd`                                                          | `0.6.0`   | `0.6.1`   | 移除 pg13 支持 |
| `pglinter`                                                      | `1.0.0`   | `1.0.1`   |                |
| `pg_session_jwt`                                                | `0.3.3`   | `0.4.0`   |                |
| `pg_anon`                                                       | `2.4.1`   | `2.5.1`   |                |
| `pg_enigma`                                                     | `0.4.0`   | `0.5.0`   |                |
| `wrappers`                                                      | `0.5.6`   | `0.5.7`   |                |
| `pg_vectorize`                                                  | `0.25.0`  | `0.26.0`  |                |
| `synchdb`                                                       | -         | `1.3`     | 仅 EL9 可用    |
{.wide .expand}




## 2025-11-20 {.update date="2025-11-20"}

| 名称                     | 旧版本   | 新版本   | 备注                       |
|--------------------------|----------|----------|----------------------------|
| `vchord`                 | `0.5.3`  | `1.0.0`  |                            |
| `pg_later`               | `0.3.1`  | `0.4.0`  |                            |
| `pgvectorscale`          | `0.8.0`  | `0.9.0`  | -pg13, +pg18               |
| `pglite_fusion`          | `0.0.5`  | `0.0.6`  |                            |
| `pgx_ulid`               | `0.2.1`  | `0.2.2`  |                            |
| `pg_search`              | `0.19.5` | `0.19.7` | 恢复由 PIGSTY 构建         |
| `citus`                  | `13.2.0` | `13.2.0` | 使用官方 tag 构建          |
| `timescaledb`            | `2.23.0` | `2.23.1` |                            |
| `pg_profile`             | `4.10`   | `4.11`   |                            |
| `pglinter`               |          | `1.0.0`  | new                        |
| `pg_typeid`              |          | `0.3.0`  | 对齐 pg18 支持             |
| `pg_enigma`              |          | `0.4.0`  | vonng patched pgrx version |
| `pg_retry`               |          | `1.0.0`  | 新增，pg17-18              |
| `pg_biscuit`             |          | `1.0`    | 新增，pg16-18              |
| `pg_weighted_statistics` |          | `1.0.0`  | 新增，pg13-18              |
| `pg_stat_monitor`        | `2.2.0`  | `2.3.0`  | 修复 PGDG pg18 缺失问题    |
| `documentdb`             | `0.106`  | `0.107`  | ferretdb 分支              |
| `polardb`                |          | `15.15`  | 15.15.5.0-38948055         |
{.wide .expand}




## 2025-11-10 {.update date="2025-11-10"}

为几乎所有扩展添加 PostgreSQL 18 支持

| 名称                    | 旧版本       | 新版本       | 备注     |
|-------------------------|--------------|--------------|----------|
| `omni_csv`              | -            | `0.1.1`      | 新增扩展 |
| `omni_datasets`         | -            | `0.1.0`      | 新增扩展 |
| `omni_shmem`            | -            | `0.1.0`      | 新增扩展 |
| `pg_csv`                | -            | `1.0.1`      | 新增扩展 |
| `pg_dbms_errlog`        | -            | `2.2`        | 新增扩展 |
| `pg_rrule`              | -            | `0.2.0`      | 新增扩展 |
| `plxslt`                | -            | `0.20140221` | 新增扩展 |
| `anon`                  | `2.3.0`      | `2.4.1`      | +pg18    |
| `collection`            | `1.0.0`      | `1.1.0`      | +pg18    |
| `credcheck`             | `3.0`        | `4.2`        | +pg18    |
| `emaj`                  | `4.7.0`      | `4.7.1`      | +pg18    |
| `explain_ui`            | `0.0.1`      | `0.0.2`      | +pg18    |
| `firebird_fdw`          | `1.4.0`      | `1.4.1`      | +pg18    |
| `logerrors`             | `2.1.3`      | `2.1.5`      | +pg18    |
| `multicorn`             | `3.0`        | `3.2`        | +pg18    |
| `omni`                  | `0.2.9`      | `0.2.14`     | +pg18    |
| `omni_email`            | `0`          | `0.1.0`      | +pg18    |
| `omni_httpc`            | `0.1.5`      | `0.1.10`     | +pg18    |
| `omni_httpd`            | `0.4.6`      | `0.4.11`     | +pg18    |
| `omni_id`               | `0.4.2`      | `0.4.3`      | +pg18    |
| `omni_kube`             | `0.1.1`      | `0.4.2`      | +pg18    |
| `omni_ledger`           | `0.1.2`      | `0.1.3`      | +pg18    |
| `omni_sql`              | `0.5.1`      | `0.5.3`      | +pg18    |
| `omni_sqlite`           | `0.1.2`      | `0.2.2`      | +pg18    |
| `omni_types`            | `0.3.4`      | `0.3.6`      | +pg18    |
| `omni_vfs`              | `0.2.1`      | `0.2.2`      | +pg18    |
| `omni_worker`           | `0.1.0`      | `0.2.1`      | +pg18    |
| `periods`               | `1.2.2`      | `1.2.3`      | +pg18    |
| `pg_bestmatch`          | `0.0.1`      | `0.0.2`      | +pg18    |
| `pg_cardano`            | `1.0.5`      | `1.1.1`      | +pg18    |
| `pg_checksums`          | `1.1`        | `1.3`        | +pg18    |
| `pg_duckdb`             | `0.3.1`      | `1.1.0`      | +pg18    |
| `pg_failover_slots`     | `1.1.0`      | `1.2.0`      | +pg18    |
| `pg_graphql`            | `1.5.11`     | `1.5.12`     | +pg18    |
| `pg_idkit`              | `0.3.1`      | `0.4.0`      | +pg18    |
| `pg_later`              | `0.3.0`      | `0.3.1`      | +pg18    |
| `pg_mooncake`           | `0.1.2`      | `0.2.0`      | +pg18    |
| `pg_net`                | `0.9.2`      | `0.20.0`     | +pg18    |
| `pg_parquet`            | `0.4.3`      | `0.5.1`      | +pg18    |
| `pg_render`             | `0.1.2`      | `0.1.3`      | +pg18    |
| `pg_session_jwt`        | `0.3.1`      | `0.3.3`      | +pg18    |
| `pg_smtp_client`        | `0.2.0`      | `0.2.1`      | +pg18    |
| `pg_sphere`             | `1.5.1`      | `1.5.2`      | +pg18    |
| `pg_statement_rollback` | `1.4`        | `1.5`        | +pg18    |
| `pg_store_plans`        | `1.8`        | `1.9`        | +pg18    |
| `pg_tle`                | `1.5.1`      | `1.5.2`      | +pg18    |
| `pg_tokenizer`          | `0.1.0`      | `0.1.1`      | +pg18    |
| `pg_uuidv7`             | `1.6.0`      | `1.7.0`      | +pg18    |
| `pgactive`              | `2.1.6`      | `2.1.7`      | +pg18    |
| `pglogical`             | `2.4.5`      | `2.4.6`      | +pg18    |
| `pglogical_origin`      | `2.4.5`      | `2.4.6`      | +pg18    |
| `pgmq`                  | `1.5.1`      | `1.7.0`      | +pg18    |
| `pgsmcrypto`            | `0.1.0`      | `0.1.1`      | +pg18    |
| `pgx_ulid`              | `0.2.0`      | `0.2.1`      | +pg18    |
| `pldbgapi`              | `1.8`        | `1.9`        | +pg18    |
| `pljava`                | `1.6.8`      | `1.6.10`     | +pg18    |
| `plprql`                | `1.0.0`      | `18.0.0`     | +pg18    |
| `roaringbitmap`         | `0.5.4`      | `0.5.5`      | +pg18    |
| `semver`                | `0.32.1`     | `0.40.0`     | +pg18    |
| `supautils`             | `2.10.0`     | `3.0.2`      | +pg18    |
| `tds_fdw`               | `2.0.4`      | `2.0.5`      | +pg18    |
| `timescaledb`           | `2.22.0`     | `2.23.0`     | +pg18    |
| `timescaledb_toolkit`   | `1.21.0`     | `1.22.0`     | +pg18    |
| `timeseries`            | `0.1.6`      | `0.1.7`      | +pg18    |
| `pg_tzf`                | `0.2.2`      | `0.2.3`      | +pg18    |
| `vchord`                | `0.5.1`      | `0.5.3`      | +pg18    |
| `vchord_bm25`           | `0.2.1`      | `0.2.2`      | +pg18    |
| `vectorize`             | `0.22.2`     | `0.25.0`     | +pg18    |
| `wrappers`              | `0.5.4`      | `0.5.6`      | +pg18    |
| `gzip`                  | `1.0.1`      | `1.0.0`      | +pg18    |
| `hypopg`                | `1.4.1`      | `1.4.2`      | +pg18    |
| `mobilitydb`            | `1.2.0`      | `1.3.0`      | +pg18    |
| `mongo_fdw`             | `5.5.1`      | `5.5.3`      | +pg18    |
| `orafce`                | `4.14.4`     | `4.14.6`     | +pg18    |
| `pg_hint_plan`          | `1.7.1`      | `1.8.0`      | +pg18    |
| `pg_ivm`                | `1.11`       | `1.13`       | +pg18    |
| `pg_partman`            | `5.2.4`      | `5.3.1`      | +pg18    |
| `pg_search`             | `0.18.1`     | `0.19.2`     | +pg18    |
| `pg_show_plans`         | `2.1.6`      | `2.1.7`      | +pg18    |
| `pgpcre`                | `1`          | `0.20190509` | +pg18    |
| `pgroonga`              | `4.0.0`      | `4.0.4`      | +pg18    |
| `pgroonga_database`     | `4.0.0`      | `4.0.4`      | +pg18    |
| `plpgsql_check`         | `2.8.2`      | `2.8.3`      | +pg18    |
| `uint`                  | `1.20231206` | `1.20250815` | +pg18    |
| `uint128`               | `1.1.0`      | `1.1.1`      | +pg18    |
| `omni_*`                | `20250525`   | `20251108`   | +pg18    |
| `acl`                   | `1.0.4`      |              | +pg18    |
| `aggs_for_arrays`       | `1.3.3`      |              | +pg18    |
| `aggs_for_vecs`         | `1.4.0`      |              | +pg18    |
| `arraymath`             | `1.1`        |              | +pg18    |
| `asn1oid`               | `1.6`        |              | +pg18    |
| `aws_s3`                | `0.0.1`      |              | +pg18    |
| `base36`                | `1.0.0`      |              | +pg18    |
| `base62`                | `0.0.1`      |              | +pg18    |
| `bzip`                  | `1.0.0`      |              | +pg18    |
| `chkpass`               | `1.0`        |              | +pg18    |
| `convert`               | `0.0.4`      |              | +pg18    |
| `count_distinct`        | `3.0.2`      |              | +pg18    |
| `country`               | `0.0.3`      |              | +pg18    |
| `cryptint`              | `1.0.0`      |              | +pg18    |
| `currency`              | `0.0.3`      |              | +pg18    |
| `data_historization`    | `1.1.0`      |              | +pg18    |
| `db_migrator`           | `1.0.0`      |              | +pg18    |
| `dbt2`                  | `0.61.7`     |              | +pg18    |
| `ddl_historization`     | `0.0.7`      |              | +pg18    |
| `ddsketch`              | `1.0.1`      |              | +pg18    |
| `decoder_raw`           | `1.0`        |              | +pg18    |
| `decoderbufs`           | `3.2.0`      |              | +pg18    |
| `emailaddr`             | `0`          |              | +pg18    |
| `envvar`                | `1.0.1`      |              | +pg18    |
| `faker`                 | `0.5.3`      |              | +pg18    |
| `financial`             | `1.0.1`      |              | +pg18    |
| `fio`                   | `1.0`        |              | +pg18    |
| `first_last_agg`        | `0.1.4`      |              | +pg18    |
| `floatfile`             | `1.3.1`      |              | +pg18    |
| `floatvec`              | `1.1.1`      |              | +pg18    |
| `geoip`                 | `0.3.0`      |              | +pg18    |
| `hashlib`               | `1.1`        |              | +pg18    |
| `hashtypes`             | `0.1.5`      |              | +pg18    |
| `hll`                   | `2.18`       |              | +pg18    |
| `hunspell_*`            | `1.0`        |              | +pg18    |
| `imgsmlr`               | `1.0`        |              | +pg18    |
| `index_advisor`         | `0.2.0`      |              | +pg18    |
| `kafka_fdw`             | `0.0.3`      |              | +pg18    |
| `login_hook`            | `1.7`        |              | +pg18    |
| `oracle_fdw`            | `2.8.0`      |              | +pg18    |
| `pg_auth_mon`           | `3.0`        |              | +pg18    |
| `pg_background`         | `1.3`        |              | +pg18    |
| `pg_bigm`               | `1.2`        |              | +pg18    |
| `pg_cron`               | `1.6.7`      |              | +pg18    |
| `pg_profile`            | `4.10`       |              | +pg18    |
| `pg_stat_kcache`        | `2.3.0`      |              | +pg18    |
| `pgdd`                  | `0.6.0`      |              | +pg18    |
| `pgjwt`                 | `0.2.0`      |              | +pg18    |
| `pgnodemx`              | `1.7`        |              | +pg18    |
| `pgsodium`              | `3.1.9`      |              | +pg18    |
| `pgtap`                 | `1.3.3`      |              | +pg18    |
| `plprofiler`            | `4.2.5`      |              | +pg18    |
| `plproxy`               | `2.11.0`     |              | +pg18    |
| `plr`                   | `8.4.8`      |              | +pg18    |
| `plv8`                  | `3.2.4`      |              | +pg18    |
| `pointcloud`            | `1.2.5`      |              | +pg18    |
| `powa`                  | `5.0.1`      |              | +pg18    |
| `prefix`                | `1.2.10`     |              | +pg18    |
| `q3c`                   | `2.0.1`      |              | +pg18    |
| `redis_fdw`             | `1.0`        |              | +pg18    |
| `session_variable`      | `3.4`        |              | +pg18    |
| `set_user`              | `4.1.0`      |              | +pg18    |
| `system_stats`          | `3.2`        |              | +pg18    |
| `temporal_tables`       | `1.2.2`      |              | +pg18    |
| `topn`                  | `2.7.0`      |              | +pg18    |
| `unit`                  | `7.10`       |              | +pg18    |
| `zhparser`              | `2.3`        |              | +pg18    |
| `zstd`                  | `1.1.2`      |              | +pg18    |
{.wide .expand}




## 2025-09-04 {.update date="2025-09-04"}

| 名称          | 旧版本    | 新版本    | 备注                   |
|---------------|-----------|-----------|------------------------|
| `timescaledb` | `2.21.1`  | `2.22.0`  |                        |
| `citus`       | `13.1.0`  | `13.2.0`  |                        |
| `documentdb`  | `0.105.0` | `0.106.0` | work with ferretdb 2.5 |
| `ddlx`        | `0.29`    | `0.30`    | + pg18                 |
| `icu_ext`     | `1.9.0`   | `1.10.0`  | + pg18                 |
| `asn1oid`     | `1.5`     | `1.6`     | + pg18                 |
| `uint128`     | `1.0.0`   | `1.1.0`   | + pg18                 |
| `toastinfo`   | `1.5`     | `1.6`     | + pg18                 |
| `vchord`      | `0.4.3`   | `0.5.1`   | pgrx 0.16.0            |
| `pg_idkit`    | `0.3.0`   | `0.3.1`   | pgrx 0.15.0            |
| `pg_search`   | `0.17.3`  | `0.18.0`  | pgrx 0.15.0            |
| `pg_parquet`  | `0.4.0`   | `0.4.3`   | pgrx 0.16.0            |
| `wrappers`    | `0.5.3`   | `0.5.4`   | pgrx 0.14.3            |
| `pg_rewrite`  | -         | `2.0.0`   | + Debian/Ubuntu (PGDG) |
| `pg_tracing`  | -         | `0.1.3-2` | + pg 14/18             |
| `pg_curl`     | `2.4`     | `2.4.5`   | new version epoch      |
| `pg_rewrite`  | -         | `2.0.0`   | Import from PGDG       |
| `pg_tracing`  | -         | `1.3.0`   | + pg14 / pg18          |
| `pgactive`    | `2.1.5`   | `2.1.6`   | + pg18                 |
| `pgsentinel`  | `1.1`     | `1.2`     | 1.2                    |
| `pg_tle`      | `1.5.1-1` | `1.5.1-2` | + pg18                 |
| `redis_fdw`   |           |           | + pg18                 |
| `pgextwlist`  | `1.17`    | `1.19`    | + pg18                 |
| `wal2json`    |           | `1.6`     | + pg18                 |
| `pgvector`    |           | `0.8.1`   | + pg18                 |
{.wide .expand}




## 2025-07-24 {.update date="2025-07-24"}

| 名称                    | 旧版本       | 新版本       | 备注                           |
|-------------------------|--------------|--------------|--------------------------------|
| `orioledb`              | `beta11 1.4` | `beta12 1.5` | 与 oriolepg 17.11 配合         |
| `oriolepg`              | `17.9`       | `17.11`      | 与 orioledb 1.5 beta12 配合    |
| `documentdb`            | `0.104.0`    | `0.105.0`    | 与 ferretdb 2.4 配合           |
| `timescaledb`           | `2.20.0`     | `2.21.1`     |                                |
| `supautils`             | `2.9.2`      | `2.10.0`     | `.so` 位置变更                 |
| `plv8`                  | `3.2.3`      | `3.2.4`      |                                |
| `postgresql_anonymizer` | `3.1.1`      | `2.3.0`      | (pgrx 0.14.3)                  |
| `wrappers`              | `0.5.0`      | `0.5.3`      | (pgrx 0.14.3) pgrx 版本变更    |
| `pgvectorscale`         | `0.7.1`      | `0.8.0`      | (pgrx 0.12.9)                  |
| `pg_search`             | `0.15.8`     | `0.17.0`     | 修复 el icu 依赖问题，直接下载 |
{.wide .expand}




## 2025-06-24 {.update date="2025-06-24"}

| 名称          | 旧版本    | 新版本                                                                   | 备注           |
|---------------|-----------|--------------------------------------------------------------------------|----------------|
| `citus`       | `13.0.3`  | `13.1.0`                                                                 |                |
| `timescaledb` | `2.20.0`  | `2.21.0`                                                                 |                |
| `vchord`      | `0.3.0`   | [`0.4.3`](https://github.com/tensorchord/VectorChord/releases/tag/0.4.3) |                |
| `pgactive`    | -         | `2.1.5`                                                                  | 需要 pgfeutils |
| `documentdb`  | `0.103.0` | `0.104.0`                                                                | 添加 arm 支持  |
{.wide .expand}




## 2025-05-26 {.update date="2025-05-26"}

| 名称           | 旧版本     | 新版本                                                    | 备注 |
|----------------|------------|-----------------------------------------------------------|------|
| `pgdd`         | `0.5.0`    | [`0.6.0`](https://github.com/rustprooflabs/pgdd)          |      |
| `convert`      | -          | [`0.0.4`](https://github.com/rustprooflabs/convert)       |      |
| `pg_idkit`     | `0.2.0`    | [`0.3.0`](https://github.com/VADOSWARE/pg_idkit)          |      |
| `pg_tokenizer` | -          | [`0.1.0`](https://github.com/tensorchord/pg_tokenizer.rs) |      |
| `pg_render`    | -          | [`0.1.2`](https://github.com/mkaski/pg_render)            |      |
| `pgx_ulid`     | -          | [`0.2.0`](https://github.com/pksunkara/pgx_ulid)          |      |
| `orioledb`     | `1.4.0b10` | [`1.4.0b11`](https://github.com/orioledb/orioledb)        |      |
{.wide .expand}




## 2025-05-22 {.update date="2025-05-22"}

| 名称           | 旧版本 | 新版本                                                                                   | 备注 |
|----------------|--------|------------------------------------------------------------------------------------------|------|
| `openhalodb`   | -      | [`14.10`](https://github.com/pgsty/openHalo)                                             |      |
| `spat`         | -      | [`0.1.0a4`](https://github.com/Florents-Tselai/spat)                                     |      |
| `pgsentinel`   | -      | [`1.1.0`](https://github.com/pgsentinel/pgsentinel/releases/tag/v1.1.0)                  |      |
| `timescaledb`  | -      | [`2.20.0`](https://github.com/timescale/timescaledb/releases/tag/2.20.0)                 |      |
| `sqlite_fdw`   | -      | [`2.5.0`](https://github.com/pgspider/sqlite_fdw/releases/tag/v2.5.0)                    |      |
| `documentdb`   | -      | [`0.103.0`](https://github.com/FerretDB/documentdb/releases/tag/v0.103.0-ferretdb-2.2.0) |      |
| `pg_tzf`       | -      | [`0.2.2`](https://github.com/ringsaturn/pg-tzf/releases/tag/v0.2.2)                      |      |
| `pg_vectorize` | -      | [`0.22.2`](https://github.com/ChuckHend/pg_vectorize/releases/tag/v0.22.2)               |      |
| `wrappers`     | -      | [`0.5.0`](https://github.com/supabase/wrappers/releases/tag/v0.5.0)                      |      |
{.wide .expand}




## 2025-05-07 {.update date="2025-05-07"}

| 名称                  | 旧版本 | 新版本                                                                                             | 备注 |
|-----------------------|--------|----------------------------------------------------------------------------------------------------|------|
| `omnigres`            | -      | [`20250507`](https://github.com/omnigres/omnigres/commit/413feff21f9f7310023d8cfd92b83f2a251b1aa4) |      |
| `citus`               | -      | [`12.0.3`](https://github.com/citusdata/citus/releases/tag/v13.0.3)                                |      |
| `timescaledb`         | -      | [`2.19.3`](https://github.com/timescale/timescaledb/releases/tag/2.19.3)                           |      |
| `supautils`           | -      | [`2.9.1`](https://github.com/supabase/supautils/releases/tag/v2.9.1)                               |      |
| `pg_envvar`           | -      | [`1.0.1`](https://github.com/theory/pg-envvar/releases/tag/v1.0.1)                                 |      |
| `pgcollection`        | -      | [`1.0.0`](https://github.com/aws/pgcollection/releases/tag/v1.0.0)                                 |      |
| `aggs_for_vecs`       | -      | [`1.4.0`](https://github.com/pjungwir/aggs_for_vecs/releases/tag/1.4.0)                            |      |
| `pg_tracing`          | -      | [`0.1.3`](https://github.com/DataDog/pg_tracing/releases/tag/v0.1.3)                               |      |
| `pgmq`                | -      | [`1.5.1`](https://github.com/pgmq/pgmq/releases/tag/v1.5.1)                                        |      |
| `pg_tzf`              | -      | [`0.2.0`](https://github.com/ringsaturn/tzf-pg/releases/tag/v0.2.0)                                |      |
| `pg_search`           | -      | [`0.15.18`](https://github.com/paradedb/paradedb/releases/tag/v0.15.18)                            |      |
| `anon`                | -      | [`2.1.1`](https://gitlab.com/dalibo/postgresql_anonymizer/-/tree/latest/debian?ref_type=heads)     |      |
| `pg_parquet`          | -      | [`0.4.0`](https://github.com/CrunchyData/pg_parquet/releases/tag/v0.3.2)                           |      |
| `pg_cardano`          | -      | [`1.0.5`](https://github.com/Fell-x27/pg_cardano/commits/master/)                                  |      |
| `pglite_fusion`       | -      | [`0.0.5`](https://github.com/frectonz/pglite-fusion/releases/tag/v0.0.5)                           |      |
| `vchord_bm25`         | -      | [`0.2.1`](https://github.com/tensorchord/VectorChord-bm25/releases/tag/0.2.1)                      |      |
| `vchord`              | -      | [`0.3.0`](https://github.com/tensorchord/VectorChord/releases/tag/0.3.0)                           |      |
| `timescaledb_toolkit` | -      | [`1.21.0`](https://github.com/timescale/timescaledb-toolkit/releases/tag/1.21.0)                   |      |
| `pgvectorscale`       | -      | [`0.7.1`](https://github.com/timescale/pgvectorscale/releases/tag/0.7.1)                           |      |
| `pg_session_jwt`      | -      | [`0.3.1`](https://github.com/neondatabase/pg_session_jwt/releases/tag/v0.3.1)                      |      |
{.wide .expand}




## 2025-03-20 {.update date="2025-03-20"}

| 名称                | 旧版本  | 新版本   | 备注 |
|---------------------|---------|----------|------|
| `timescaledb`       | -       | `2.19.0` |      |
| `citus`             | -       | `13.0.2` |      |
| `documentdb`        | -       | `1.102`  |      |
| `pg_analytics`      | -       | `0.3.7`  |      |
| `pg_search`         | -       | `0.15.8` |      |
| `emaj`              | -       | `4.6.0`  |      |
| `pgsql_tweaks`      | -       | `0.11.0` |      |
| `pgvectorscale`     | -       | `0.6.0`  |      |
| `pg_session_jwt`    | -       | `0.2.0`  |      |
| `wrappers`          | -       | `0.4.5`  |      |
| `pg_parquet`        | -       | `0.3.1`  |      |
| `vchord`            | -       | `0.2.2`  |      |
| `pg_tle`            | `1.2.0` | `1.5.0`  |      |
| `supautils`         | `2.5.0` | `2.6.0`  |      |
| `sslutils`          | `1.3`   | `1.4`    |      |
| `pg_profile`        | `4.7`   | `4.8`    |      |
| `pg_jsonschema`     | `0.3.2` | `0.3.3`  |      |
| `pg_incremental`    | `1.1.1` | `1.2.0`  |      |
| `ddl_historization` | `0.7`   | `0.0.7`  |      |
| `pg_sqlog`          | `3.1.7` | `1.6`    |      |
| `pg_random`         | -       | -        |      |
| `pg_stat_monitor`   | `2.1.0` | `2.1.1`  |      |
| `pg_profile`        | `4.7`   | `4.8`    |      |
{.wide .expand}




## 2024-10-16 {.update date="2024-10-16"}

| 名称              | 旧版本 | 新版本    | 备注           |
|-------------------|--------|-----------|----------------|
| `pg_timeseries`   | -      | `0.1.6`   |                |
| `pgmq`            | -      | `1.4.4`   |                |
| `pg_protobuf`     | -      | `16` `17` |                |
| `pg_uuidv7`       | -      | `1.6`     |                |
| `pg_readonly`     | -      | `latest`  |                |
| `pgddl`           | -      | `0.28`    |                |
| `pg_safeupdate`   | -      | `latest`  |                |
| `pg_stat_monitor` | -      | `2.1`     |                |
| `pg_profile`      | -      | `4.7`     |                |
| `system_stats`    | -      | `3.2`     |                |
| `pg_auth_mon`     | -      | `3.0`     |                |
| `login_hook`      | -      | `1.6`     |                |
| `logerrors`       | -      | `2.1.3`   |                |
| `pg_orphaned`     | -      | `latest`  |                |
| `pgnodemx`        | -      | `1.7`     |                |
| `sslutils`        | -      | `1.4`     | +pg16， +pg17) |
{.wide .expand}
