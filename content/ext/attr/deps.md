---
title: "依赖关系"
linkTitle: "依赖关系"
description: "具有扩展依赖关系的 PostgreSQL 扩展"
weight: 30
---

共有 **138** 个扩展依赖其他扩展，**82** 个扩展被其他扩展所依赖。

## 上游依赖

以下 **138** 个扩展需要先安装其他扩展才能使用：

| **扩展名** | **上游依赖** | **描述** |
|:-----------|:-------------|:---------|
| [`timeseries`](/ext/e/timeseries) | [`pg_cron`](/ext/e/pg_cron) [`pg_partman`](/ext/e/pg_partman) | 时序数据API封装 |
| [`periods`](/ext/e/periods) | [`btree_gist`](/ext/e/btree_gist) | 为 PERIODs 和 SYSTEM VERSIONING 提供标准 SQL 功能 |
| [`emaj`](/ext/e/emaj) | [`btree_gist`](/ext/e/btree_gist) [`dblink`](/ext/e/dblink) | 让数据库的子集具有细粒度日志和时间旅行功能 |
| [`table_version`](/ext/e/table_version) | [`plpgsql`](/ext/e/plpgsql) | PostgreSQL 版本控制表扩展 |
| [`pg_later`](/ext/e/pg_later) | [`pgmq`](/ext/e/pgmq) | 执行查询，并在稍后异步获取查询结果 |
| [`pg_dispatch`](/ext/e/pg_dispatch) | [`pgcrypto`](/ext/e/pgcrypto) [`pg_cron`](/ext/e/pg_cron) | 基于 pg_cron 的异步 SQL 分发器 |
| [`postgis_topology`](/ext/e/postgis_topology) | [`postgis`](/ext/e/postgis) | PostGIS 拓扑空间类型和函数 |
| [`postgis_raster`](/ext/e/postgis_raster) | [`postgis`](/ext/e/postgis) | PostGIS 光栅类型和函数 |
| [`postgis_sfcgal`](/ext/e/postgis_sfcgal) | [`postgis`](/ext/e/postgis) | PostGIS SFCGAL 函数 |
| [`postgis_tiger_geocoder`](/ext/e/postgis_tiger_geocoder) | [`postgis`](/ext/e/postgis) [`fuzzystrmatch`](/ext/e/fuzzystrmatch) | PostGIS tiger 地理编码器和反向地理编码器 |
| [`pgrouting`](/ext/e/pgrouting) | [`plpgsql`](/ext/e/plpgsql) [`postgis`](/ext/e/postgis) | 提供寻路能力 |
| [`pointcloud_postgis`](/ext/e/pointcloud_postgis) | [`postgis`](/ext/e/postgis) [`pointcloud`](/ext/e/pointcloud) | 将激光雷达点云与PostGIS几何类型相集成 |
| [`h3_postgis`](/ext/e/h3_postgis) | [`h3`](/ext/e/h3) [`postgis`](/ext/e/postgis) [`postgis_raster`](/ext/e/postgis_raster) | H3与PostGIS集成的扩展插件 |
| [`geoip`](/ext/e/geoip) | [`ip4r`](/ext/e/ip4r) | IP 地理位置扩展（围绕 MaxMind GeoLite 数据集的包装器） |
| [`pg_eviltransform`](/ext/e/pg_eviltransform) | [`postgis`](/ext/e/postgis) | 基于PostGIS ST_Transform 的 BD09/GCJ02 坐标转换扩展 |
| [`pghydro`](/ext/e/pghydro) | [`plpgsql`](/ext/e/plpgsql) [`postgis`](/ext/e/postgis) | PostgreSQL/PostGIS 排水网络分析核心扩展 |
| [`pgh_raster`](/ext/e/pgh_raster) | [`plpgsql`](/ext/e/plpgsql) [`postgis`](/ext/e/postgis) [`postgis_raster`](/ext/e/postgis_raster) [`pghydro`](/ext/e/pghydro) | PgHydro 栅格水文分析扩展 |
| [`pgh_hgm`](/ext/e/pgh_hgm) | [`plpgsql`](/ext/e/plpgsql) [`postgis`](/ext/e/postgis) [`postgis_raster`](/ext/e/postgis_raster) [`pghydro`](/ext/e/pghydro) [`pgh_raster`](/ext/e/pgh_raster) | PgHydro 水文地貌分析扩展 |
| [`pgh_output`](/ext/e/pgh_output) | [`plpgsql`](/ext/e/plpgsql) [`postgis`](/ext/e/postgis) [`pghydro`](/ext/e/pghydro) | PgHydro 输出与报表扩展 |
| [`pgh_output_en_au`](/ext/e/pgh_output_en_au) | [`plpgsql`](/ext/e/plpgsql) [`postgis`](/ext/e/postgis) [`pghydro`](/ext/e/pghydro) | PgHydro 澳式英语输出扩展 |
| [`pgh_output_pt_br`](/ext/e/pgh_output_pt_br) | [`plpgsql`](/ext/e/plpgsql) [`postgis`](/ext/e/postgis) [`pghydro`](/ext/e/pghydro) | PgHydro 巴西葡语输出扩展 |
| [`pgh_consistency`](/ext/e/pgh_consistency) | [`plpgsql`](/ext/e/plpgsql) [`postgis`](/ext/e/postgis) [`pghydro`](/ext/e/pghydro) | PgHydro Pfafstetter 一致性检查扩展 |
| [`mobilitydb`](/ext/e/mobilitydb) | [`postgis`](/ext/e/postgis) | MobilityDB 地理空间轨迹数据管理与分析平台 |
| [`mobilitydb_datagen`](/ext/e/mobilitydb_datagen) | [`mobilitydb`](/ext/e/mobilitydb) | MobilityDB随机数据生成函数 |
| [`earthdistance`](/ext/e/earthdistance) | [`cube`](/ext/e/cube) | 计算地球表面上的大圆距离 |
| [`qdgc_postgis`](/ext/e/qdgc_postgis) | [`qdgc`](/ext/e/qdgc) [`postgis`](/ext/e/postgis) | 为 QDGC 增加 PostGIS geometry/geography 绑定与区域到网格单元的填充能力。 |
| [`vchord`](/ext/e/vchord) | [`vector`](/ext/e/vector) | 使用Rust重写的高性能向量扩展 |
| [`vectorscale`](/ext/e/vectorscale) | [`vector`](/ext/e/vector) | 使用DiskANN算法对向量进行高效索引 |
| [`vectorize`](/ext/e/vectorize) | [`pg_cron`](/ext/e/pg_cron) [`pgmq`](/ext/e/pgmq) [`vector`](/ext/e/vector) | 在PostgreSQL中封装RAG向量检索服务 |
| [`pg_grammar_guard`](/ext/e/pg_grammar_guard) | [`pg_living_assertions`](/ext/e/pg_living_assertions) | 根据实时目录生成语法并检测已批准语法的漂移 |
| [`jev`](/ext/e/jev) | [`plpython3u`](/ext/e/plpython3u) | 通过兼容 Jev 的 API 实现自然语言行过滤、排序和分类 |
| [`pg4ml`](/ext/e/pg4ml) | [`plpgsql`](/ext/e/plpgsql) [`tablefunc`](/ext/e/tablefunc) [`cube`](/ext/e/cube) [`plpython3u`](/ext/e/plpython3u) | PG4ML是一个机器学习框架 |
| [`pgmnemo`](/ext/e/pgmnemo) | [`vector`](/ext/e/vector) | PostgreSQL 单计划多模态智能体记忆扩展 |
| [`pg_pinecone`](/ext/e/pg_pinecone) | [`vector`](/ext/e/vector) | 在 PostgreSQL 内提供 Pinecone 兼容的向量、全文与远程搜索引擎 |
| [`biscuit`](/ext/e/biscuit) | [`plpgsql`](/ext/e/plpgsql) | 使用IAM的高性能文本模式匹配 |
| [`textsearch_intl`](/ext/e/textsearch_intl) | [`unaccent`](/ext/e/unaccent) | 结合 ICU 分词、规范化与 n-gram 匹配的多语言全文检索 |
| [`pg_mooncake`](/ext/e/pg_mooncake) | [`pg_duckdb`](/ext/e/pg_duckdb) | 为 PostgreSQL 表创建只读列存镜像 |
| [`pg_partman`](/ext/e/pg_partman) | [`plpgsql`](/ext/e/plpgsql) | 用于按时间或 ID 管理分区表的扩展 |
| [`pg_lake`](/ext/e/pg_lake) | [`pg_lake_copy`](/ext/e/pg_lake_copy) [`pg_lake_table`](/ext/e/pg_lake_table) | Snowflake 开源的 PostgreSQL 数据湖与 Iceberg 集成扩展 |
| [`pg_extension_updater`](/ext/e/pg_extension_updater) | [`pg_extension_base`](/ext/e/pg_extension_base) | 在数据库启动时自动执行 ALTER EXTENSION UPDATE 的扩展更新器 |
| [`pg_lake_engine`](/ext/e/pg_lake_engine) | [`pg_extension_base`](/ext/e/pg_extension_base) [`pg_map`](/ext/e/pg_map) | 用于数据湖查询的查询引擎 |
| [`pg_lake_iceberg`](/ext/e/pg_lake_iceberg) | [`pg_lake_engine`](/ext/e/pg_lake_engine) [`plpgsql`](/ext/e/plpgsql) | PostgreSQL 中的 Iceberg 实现 |
| [`pg_lake_table`](/ext/e/pg_lake_table) | [`btree_gist`](/ext/e/btree_gist) [`pg_lake_engine`](/ext/e/pg_lake_engine) [`pg_lake_iceberg`](/ext/e/pg_lake_iceberg) | 数据湖表和 Iceberg 表 |
| [`pg_lake_copy`](/ext/e/pg_lake_copy) | [`pg_lake_engine`](/ext/e/pg_lake_engine) [`pg_lake_iceberg`](/ext/e/pg_lake_iceberg) [`pg_lake_table`](/ext/e/pg_lake_table) | 在 PostgreSQL 与对象存储数据湖文件之间执行 COPY 的扩展 |
| [`pg_lake_spatial`](/ext/e/pg_lake_spatial) | [`pg_lake`](/ext/e/pg_lake) [`postgis`](/ext/e/postgis) | 通过 PostGIS 与基于 GDAL 的流程为 pg_lake 增加地理空间文件格式和空间函数支持。 |
| [`pgq_node`](/ext/e/pgq_node) | [`pgq`](/ext/e/pgq) | 为级联 PgQ 队列注册节点并跟踪消费进度 |
| [`pgmb`](/ext/e/pgmb) | [`pg_cron`](/ext/e/pg_cron) [`http`](/ext/e/http) | 一个简单的PostgreSQL消息代理系统 |
| [`fsm_core`](/ext/e/fsm_core) | [`ltree`](/ext/e/ltree) [`pgmq`](/ext/e/pgmq) [`pg_cron`](/ext/e/pg_cron) | PostgreSQL 有限状态机工具包 |
| [`pg_statecharts`](/ext/e/pg_statecharts) | [`ltree`](/ext/e/ltree) | 层次状态机与事务性事件处理 |
| [`pg_statecharts_dev`](/ext/e/pg_statecharts_dev) | [`pg_statecharts`](/ext/e/pg_statecharts) | pg_statecharts 的 SCXML 导入与迁移开发工具 |
| [`pg_lion_citext`](/ext/e/pg_lion_citext) | [`pg_lion`](/ext/e/pg_lion) [`citext`](/ext/e/citext) | 为 lion 索引提供大小写不敏感的 citext 运算符类 |
| [`pg_lion_vector`](/ext/e/pg_lion_vector) | [`pg_lion`](/ext/e/pg_lion) [`vector`](/ext/e/vector) | 为 pgvector 的 vector 与 halfvec 提供带过滤的近邻索引 |
| [`index_advisor`](/ext/e/index_advisor) | [`hypopg`](/ext/e/hypopg) | 查询索引建议器 |
| [`provsql`](/ext/e/provsql) | [`uuid-ossp`](/ext/e/uuid-ossp) | PostgreSQL 半环溯源、概率与不确定性管理扩展 |
| [`omni_auth`](/ext/e/omni_auth) | [`omni_types`](/ext/e/omni_types) [`omni_id`](/ext/e/omni_id) [`pgcrypto`](/ext/e/pgcrypto) [`btree_gist`](/ext/e/btree_gist) [`omni_polyfill`](/ext/e/omni_polyfill) | Omnigres 基础会话认证管理模块 |
| [`omni_aws`](/ext/e/omni_aws) | [`omni_httpc`](/ext/e/omni_httpc) [`pgcrypto`](/ext/e/pgcrypto) [`omni_xml`](/ext/e/omni_xml) [`omni_web`](/ext/e/omni_web) | Omnigres AWS S3 API封装 |
| [`omni_cloudevents`](/ext/e/omni_cloudevents) | [`omni_web`](/ext/e/omni_web) | Omnigres CloudEvents 支持 |
| [`omni_containers`](/ext/e/omni_containers) | [`omni_httpc`](/ext/e/omni_httpc) [`omni_web`](/ext/e/omni_web) | Omnigres Docker容器管理模块 |
| [`omni_credentials`](/ext/e/omni_credentials) | [`pgcrypto`](/ext/e/pgcrypto) [`omni_os`](/ext/e/omni_os) | Omnigres 应用密钥管理模块 |
| [`omni_email`](/ext/e/omni_email) | [`omni_id`](/ext/e/omni_id) [`omni_cloudevents`](/ext/e/omni_cloudevents) [`omni_polyfill`](/ext/e/omni_polyfill) | Omnigres Email 框架 |
| [`omni_httpc`](/ext/e/omni_httpc) | [`omni_http`](/ext/e/omni_http) [`omni_types`](/ext/e/omni_types) | Omnigres HTTP客户端 |
| [`omni_httpd`](/ext/e/omni_httpd) | [`omni_types`](/ext/e/omni_types) [`omni_http`](/ext/e/omni_http) | Omnigres HTTP服务器 |
| [`omni_kube`](/ext/e/omni_kube) | [`omni_httpc`](/ext/e/omni_httpc) [`omni_web`](/ext/e/omni_web) [`omni_var`](/ext/e/omni_var) [`omni_yaml`](/ext/e/omni_yaml) | Omnigres Kubernetes集成模块 |
| [`omni_ledger`](/ext/e/omni_ledger) | [`omni_id`](/ext/e/omni_id) [`omni_polyfill`](/ext/e/omni_polyfill) | Omnigres 金融账本模块 |
| [`omni_python`](/ext/e/omni_python) | [`plpython3u`](/ext/e/plpython3u) | Omnigres 第一类Python支持模块 |
| [`omni_rest`](/ext/e/omni_rest) | [`omni_httpd`](/ext/e/omni_httpd) [`omni_sql`](/ext/e/omni_sql) [`omni_web`](/ext/e/omni_web) [`omni_var`](/ext/e/omni_var) [`pgcrypto`](/ext/e/pgcrypto) | Omnigres REST API 工具包 |
| [`omni_schema`](/ext/e/omni_schema) | [`omni_sql`](/ext/e/omni_sql) [`omni_vfs`](/ext/e/omni_vfs) [`omni_polyfill`](/ext/e/omni_polyfill) [`omni_yaml`](/ext/e/omni_yaml) [`dblink`](/ext/e/dblink) [`postgres_fdw`](/ext/e/postgres_fdw) [`omni_types`](/ext/e/omni_types) [`omni_cloudevents`](/ext/e/omni_cloudevents) | Omnigres 高级模式管理组件 |
| [`omni_session`](/ext/e/omni_session) | [`omni_var`](/ext/e/omni_var) [`omni_id`](/ext/e/omni_id) [`omni_web`](/ext/e/omni_web) [`omni_httpd`](/ext/e/omni_httpd) [`omni_polyfill`](/ext/e/omni_polyfill) | Omnigres 会话管理器 |
| [`omni_test`](/ext/e/omni_test) | [`dblink`](/ext/e/dblink) [`omni_cloudevents`](/ext/e/omni_cloudevents) | Omnigres 测试框架 |
| [`omni_vfs`](/ext/e/omni_vfs) | [`omni_vfs_types_v1`](/ext/e/omni_vfs_types_v1) [`dblink`](/ext/e/dblink) | Omnigres 虚拟文件系统 |
| [`pg_stash_advice`](/ext/e/pg_stash_advice) | [`pg_plan_advice`](/ext/e/pg_plan_advice) | 按查询 ID 存储并自动应用执行计划建议 |
| [`hstore_pllua`](/ext/e/hstore_pllua) | [`hstore`](/ext/e/hstore) [`pllua`](/ext/e/pllua) | Lua 程序语言的Hstore适配扩展 |
| [`hstore_plluau`](/ext/e/hstore_plluau) | [`hstore`](/ext/e/hstore) [`plluau`](/ext/e/plluau) | Lua 程序语言的Hstore适配扩展（不受信任的） |
| [`plpgsql_check`](/ext/e/plpgsql_check) | [`plpgsql`](/ext/e/plpgsql) | PL/pgSQL 函数的附加校验、性能分析与诊断工具 |
| [`pgsqlmock`](/ext/e/pgsqlmock) | [`plpgsql`](/ext/e/plpgsql) [`pgtap`](/ext/e/pgtap) | 为 PostgreSQL 单元测试提供函数 Mock、表和视图伪造能力 |
| [`jsonb_plruby`](/ext/e/jsonb_plruby) | [`plruby`](/ext/e/plruby) | 在 jsonb 与 PL/Ruby 原生 Ruby 数据之间转换 |
| [`hstore_plruby`](/ext/e/hstore_plruby) | [`hstore`](/ext/e/hstore) [`plruby`](/ext/e/plruby) | 在 hstore 与 PL/Ruby 的 Ruby Hash 之间转换 |
| [`ltree_plruby`](/ext/e/ltree_plruby) | [`ltree`](/ext/e/ltree) [`plruby`](/ext/e/plruby) | 在 ltree 与 PL/Ruby 的 Ruby Array 之间转换 |
| [`pgtap`](/ext/e/pgtap) | [`plpgsql`](/ext/e/plpgsql) | PostgreSQL单元测试框架 |
| [`faker`](/ext/e/faker) | [`plpython3u`](/ext/e/plpython3u) | 插入生成的测试伪造数据，Python库的包装 |
| [`bool_plperl`](/ext/e/bool_plperl) | [`plperl`](/ext/e/plperl) | 在 bool 和 plperl 之间转换 |
| [`hstore_plperl`](/ext/e/hstore_plperl) | [`hstore`](/ext/e/hstore) [`plperl`](/ext/e/plperl) | 在 hstore 和 plperl 之间转换适配类型 |
| [`jsonb_plperl`](/ext/e/jsonb_plperl) | [`plperl`](/ext/e/plperl) | 在 jsonb 和 plperl 之间转换 |
| [`bool_plperlu`](/ext/e/bool_plperlu) | [`plperlu`](/ext/e/plperlu) | 在 bool 和 plperlu 之间转换 |
| [`jsonb_plperlu`](/ext/e/jsonb_plperlu) | [`plperlu`](/ext/e/plperlu) | 在 jsonb 和 plperlu 之间转换 |
| [`hstore_plperlu`](/ext/e/hstore_plperlu) | [`hstore`](/ext/e/hstore) [`plperlu`](/ext/e/plperlu) | 在 hstore 和 plperlu 之间转换适配类型 |
| [`jsonb_plpython3u`](/ext/e/jsonb_plpython3u) | [`plpython3u`](/ext/e/plpython3u) | 在 jsonb 和 plpython3u 之间转换 |
| [`ltree_plpython3u`](/ext/e/ltree_plpython3u) | [`ltree`](/ext/e/ltree) [`plpython3u`](/ext/e/plpython3u) | 在 ltree 和 plpython3u 之间转换 |
| [`hstore_plpython3u`](/ext/e/hstore_plpython3u) | [`hstore`](/ext/e/hstore) [`plpython3u`](/ext/e/plpython3u) | 在 hstore 和 plpython3u 之间转换 |
| [`unit`](/ext/e/unit) | [`plpgsql`](/ext/e/plpgsql) | SI 国标单位扩展 |
| [`pgfaceting`](/ext/e/pgfaceting) | [`roaringbitmap`](/ext/e/roaringbitmap) | 使用倒排索引的高速切面查询 |
| [`pg_xenophile`](/ext/e/pg_xenophile) | [`hstore`](/ext/e/hstore) | PostgreSQL i8n与l10n工具包 |
| [`l10n_table_dependent_extension`](/ext/e/l10n_table_dependent_extension) | [`pg_xenophile`](/ext/e/pg_xenophile) | PostgreSQL l10n 工具包 |
| [`currency`](/ext/e/currency) | [`plpgsql`](/ext/e/plpgsql) | 使用1字节表示的货币数据类型 |
| [`pg_fsql`](/ext/e/pg_fsql) | [`plpgsql`](/ext/e/plpgsql) | 支持 JSONB 驱动执行的递归 SQL 模板引擎 |
| [`pglock`](/ext/e/pglock) | [`pg_cron`](/ext/e/pg_cron) | 在 PostgreSQL 内实现轻量级分布式锁服务 |
| [`pgjwt`](/ext/e/pgjwt) | [`pgcrypto`](/ext/e/pgcrypto) | JSON Web Token API 的PG实现 (supabase) |
| [`pg_readme`](/ext/e/pg_readme) | [`hstore`](/ext/e/hstore) | 根据 PostgreSQL COMMENT 对象生成 Markdown README |
| [`ddl_historization`](/ext/e/ddl_historization) | [`plpgsql`](/ext/e/plpgsql) | 用SQL将所有DDL变更写入到数据库表中 |
| [`data_historization`](/ext/e/data_historization) | [`plpgsql`](/ext/e/plpgsql) | 用SQL将数据变更历史保存到分区表中 |
| [`schedoc`](/ext/e/schedoc) | [`ddl_historization`](/ext/e/ddl_historization) | 在Django与DBT之间通过注释文档交换元数据 |
| [`sparql`](/ext/e/sparql) | [`plperl`](/ext/e/plperl) [`plperlu`](/ext/e/plperlu) | 使用SQL查询SPARQL数据源 |
| [`fbsql`](/ext/e/fbsql) | [`plr`](/ext/e/plr) | 在 SQL 中保持关系闭包的公式化统计建模扩展 |
| [`pg_accumulator`](/ext/e/pg_accumulator) | [`plpgsql`](/ext/e/plpgsql) | PostgreSQL 中用于余额与周转跟踪的累积寄存器 |
| [`pgautofailover`](/ext/e/pgautofailover) | [`btree_gist`](/ext/e/btree_gist) | PG 自动故障迁移 |
| [`pg_upless`](/ext/e/pg_upless) | [`plpgsql`](/ext/e/plpgsql) | 检测表上的无用UPDATE |
| [`pgcozy`](/ext/e/pgcozy) | [`pg_buffercache`](/ext/e/pg_buffercache) [`pg_prewarm`](/ext/e/pg_prewarm) | 根据先前的pg_buffercache快照预热内存缓冲区 |
| [`pg_column_tetris`](/ext/e/pg_column_tetris) | [`plpgsql`](/ext/e/plpgsql) | 强制采用最优列对齐顺序，以减少 PostgreSQL 行数据中的填充浪费。 |
| [`cat_tools`](/ext/e/cat_tools) | [`plpgsql`](/ext/e/plpgsql) | 用于操作 PostgreSQL 系统目录的工具集 |
| [`pg_drop_events`](/ext/e/pg_drop_events) | [`plpgsql`](/ext/e/plpgsql) | 记录删表删列删视图的事务号，辅助PITR确定时间点 |
| [`pgelog`](/ext/e/pgelog) | [`dblink`](/ext/e/dblink) [`pg_variables`](/ext/e/pg_variables) | 通过伪自治事务实现扩展日志记录 |
| [`pg_profile`](/ext/e/pg_profile) | [`dblink`](/ext/e/dblink) [`plpgsql`](/ext/e/plpgsql) | PostgreSQL 数据库负载记录与AWR报表工具 |
| [`pgfr_record`](/ext/e/pgfr_record) | [`pg_cron`](/ext/e/pg_cron) | 基于 pg_cron 的服务端 PostgreSQL 性能飞行记录器 |
| [`pgfr_analyze`](/ext/e/pgfr_analyze) | [`pgfr_record`](/ext/e/pgfr_record) | pgfr_record 采集数据的报告与性能分析函数 |
| [`pgtelemetry`](/ext/e/pgtelemetry) | [`pg_stat_statements`](/ext/e/pg_stat_statements) [`plpgsql`](/ext/e/plpgsql) | 监控数据库活动、WAL、复制与存储的 SQL 视图 |
| [`pg_statviz`](/ext/e/pg_statviz) | [`plpgsql`](/ext/e/plpgsql) | 采集 PostgreSQL 统计快照，用于时序分析与可视化 |
| [`pg_stat_kcache`](/ext/e/pg_stat_kcache) | [`pg_stat_statements`](/ext/e/pg_stat_statements) | 内核统计信息收集 |
| [`pg_proctab`](/ext/e/pg_proctab) | [`pgnodemx`](/ext/e/pgnodemx) | 通过SQL接口访问操作系统进程表 |
| [`pg_sqlog`](/ext/e/pg_sqlog) | [`file_fdw`](/ext/e/file_fdw) | 提供访问PostgreSQL日志的SQL接口 |
| [`powa`](/ext/e/powa) | [`plpgsql`](/ext/e/plpgsql) [`pg_stat_statements`](/ext/e/pg_stat_statements) [`btree_gist`](/ext/e/btree_gist) | PostgreSQL 工作负载分析器-核心 |
| [`column_encrypt`](/ext/e/column_encrypt) | [`pgcrypto`](/ext/e/pgcrypto) | 透明列级加密扩展，提供 encrypted_text 与 encrypted_bytea 类型 |
| [`pg_auditor`](/ext/e/pg_auditor) | [`hstore`](/ext/e/hstore) | 审计数据变更并提供闪回能力 |
| [`pg_jobmon`](/ext/e/pg_jobmon) | [`dblink`](/ext/e/dblink) | 记录和监控函数 |
| [`pgcryptokey`](/ext/e/pgcryptokey) | [`pgcrypto`](/ext/e/pgcrypto) | PG密钥管理 |
| [`pgbouncer_fdw`](/ext/e/pgbouncer_fdw) | [`dblink`](/ext/e/dblink) | 用SQL查询pgbouncer统计信息，并执行pgbouncer命令 |
| [`documentdb`](/ext/e/documentdb) | [`documentdb_core`](/ext/e/documentdb_core) [`pg_cron`](/ext/e/pg_cron) [`postgis`](/ext/e/postgis) [`tsm_system_rows`](/ext/e/tsm_system_rows) [`vector`](/ext/e/vector) | 微软DocumentDB的API层 |
| [`documentdb_extended_rum`](/ext/e/documentdb_extended_rum) | [`documentdb`](/ext/e/documentdb) | DocumentDB扩展RUM索引访问方法 |
| [`ora_btree_gin`](/ext/e/ora_btree_gin) | [`ivorysql_ora`](/ext/e/ivorysql_ora) | Oracle 数据类型 GIN 索引支持 |
| [`ora_btree_gist`](/ext/e/ora_btree_gist) | [`ivorysql_ora`](/ext/e/ivorysql_ora) | Oracle 数据类型 GiST 索引支持 |
| [`db2fce`](/ext/e/db2fce) | [`plpgsql`](/ext/e/plpgsql) | 为 PostgreSQL 提供 DB2 兼容函数、类型、操作符与 SYSIBM.SYSDUMMY1。 |
| [`plpgsql_wrap`](/ext/e/plpgsql_wrap) | [`plpgsql`](/ext/e/plpgsql) | Oracle WRAP 等价的 PL/pgSQL 语言处理器，以 AES-256-GCM 加密存储过程源码。 |
| [`pg_dbms_lock`](/ext/e/pg_dbms_lock) | [`pg_background`](/ext/e/pg_background) | 为PG添加对 Oracle DBMS_LOCK 的完整兼容性支持 |
| [`pg_utl_smtp`](/ext/e/pg_utl_smtp) | [`plperlu`](/ext/e/plperlu) | Oracle UTL_SMTP 兼容扩展（基于 plperlu） |
| [`babelfishpg_tsql`](/ext/e/babelfishpg_tsql) | [`babelfishpg_common`](/ext/e/babelfishpg_common) [`uuid-ossp`](/ext/e/uuid-ossp) | SQL Server SQL语法兼容性扩展 |
| [`babelfishpg_tds`](/ext/e/babelfishpg_tds) | [`babelfishpg_tsql`](/ext/e/babelfishpg_tsql) | SQL Server TDS线缆协议兼容扩展 |
| [`pglogical_ticker`](/ext/e/pglogical_ticker) | [`pglogical`](/ext/e/pglogical) | pglogical复制延迟以秒计的精确视图 |
| [`pgl_ddl_deploy`](/ext/e/pgl_ddl_deploy) | [`pglogical`](/ext/e/pglogical) | 使用 pglogical 执行自动 DDL 部署 |
| [`mimeo`](/ext/e/mimeo) | [`dblink`](/ext/e/dblink) | 在PostgreSQL实例间进行表级复制 |
{.ext-table .wide .expand}

## 下游依赖

以下 **82** 个扩展被其他扩展所依赖：

| **扩展名** | **下游依赖** | **描述** |
|:-----------|:-------------|:---------|
| [`pg_cron`](/ext/e/pg_cron) | [`documentdb`](/ext/e/documentdb) [`fsm_core`](/ext/e/fsm_core) [`pg_dispatch`](/ext/e/pg_dispatch) [`pgfr_record`](/ext/e/pgfr_record) [`pglock`](/ext/e/pglock) [`pgmb`](/ext/e/pgmb) [`timeseries`](/ext/e/timeseries) [`vectorize`](/ext/e/vectorize) | 定时任务调度器 |
| [`pg_background`](/ext/e/pg_background) | [`pg_dbms_lock`](/ext/e/pg_dbms_lock) | 在后台运行 SQL 查询 |
| [`postgis`](/ext/e/postgis) | [`documentdb`](/ext/e/documentdb) [`h3_postgis`](/ext/e/h3_postgis) [`mobilitydb`](/ext/e/mobilitydb) [`pg_eviltransform`](/ext/e/pg_eviltransform) [`pg_lake_spatial`](/ext/e/pg_lake_spatial) [`pgh_consistency`](/ext/e/pgh_consistency) [`pgh_hgm`](/ext/e/pgh_hgm) [`pgh_output`](/ext/e/pgh_output) [`pgh_output_en_au`](/ext/e/pgh_output_en_au) [`pgh_output_pt_br`](/ext/e/pgh_output_pt_br) [`pgh_raster`](/ext/e/pgh_raster) [`pghydro`](/ext/e/pghydro) [`pgrouting`](/ext/e/pgrouting) [`pointcloud_postgis`](/ext/e/pointcloud_postgis) [`postgis_raster`](/ext/e/postgis_raster) [`postgis_sfcgal`](/ext/e/postgis_sfcgal) [`postgis_tiger_geocoder`](/ext/e/postgis_tiger_geocoder) [`postgis_topology`](/ext/e/postgis_topology) [`qdgc_postgis`](/ext/e/qdgc_postgis) | PostGIS 几何和地理空间扩展 |
| [`postgis_raster`](/ext/e/postgis_raster) | [`h3_postgis`](/ext/e/h3_postgis) [`pgh_hgm`](/ext/e/pgh_hgm) [`pgh_raster`](/ext/e/pgh_raster) | PostGIS 光栅类型和函数 |
| [`pointcloud`](/ext/e/pointcloud) | [`pointcloud_postgis`](/ext/e/pointcloud_postgis) | 提供激光雷达点云数据类型支持 |
| [`h3`](/ext/e/h3) | [`h3_postgis`](/ext/e/h3_postgis) | H3六边形层级索引支持 |
| [`pghydro`](/ext/e/pghydro) | [`pgh_consistency`](/ext/e/pgh_consistency) [`pgh_hgm`](/ext/e/pgh_hgm) [`pgh_output`](/ext/e/pgh_output) [`pgh_output_en_au`](/ext/e/pgh_output_en_au) [`pgh_output_pt_br`](/ext/e/pgh_output_pt_br) [`pgh_raster`](/ext/e/pgh_raster) | PostgreSQL/PostGIS 排水网络分析核心扩展 |
| [`pgh_raster`](/ext/e/pgh_raster) | [`pgh_hgm`](/ext/e/pgh_hgm) | PgHydro 栅格水文分析扩展 |
| [`mobilitydb`](/ext/e/mobilitydb) | [`mobilitydb_datagen`](/ext/e/mobilitydb_datagen) | MobilityDB 地理空间轨迹数据管理与分析平台 |
| [`qdgc`](/ext/e/qdgc) | [`qdgc_postgis`](/ext/e/qdgc_postgis) | 用纯 SQL 编码、解码、遍历和填充扩展四分之一度网格单元（QDGC）编码。 |
| [`vector`](/ext/e/vector) | [`documentdb`](/ext/e/documentdb) [`pg_lion_vector`](/ext/e/pg_lion_vector) [`pg_pinecone`](/ext/e/pg_pinecone) [`pgmnemo`](/ext/e/pgmnemo) [`vchord`](/ext/e/vchord) [`vectorize`](/ext/e/vectorize) [`vectorscale`](/ext/e/vectorscale) | 向量数据类型和 ivfflat / hnsw 访问方法 |
| [`fuzzystrmatch`](/ext/e/fuzzystrmatch) | [`postgis_tiger_geocoder`](/ext/e/postgis_tiger_geocoder) | 确定字符串之间的相似性和距离 |
| [`pg_duckdb`](/ext/e/pg_duckdb) | [`pg_mooncake`](/ext/e/pg_mooncake) | 在PostgreSQL中的嵌入式DuckDB扩展 |
| [`pg_partman`](/ext/e/pg_partman) | [`timeseries`](/ext/e/timeseries) | 用于按时间或 ID 管理分区表的扩展 |
| [`pg_lake`](/ext/e/pg_lake) | [`pg_lake_spatial`](/ext/e/pg_lake_spatial) | Snowflake 开源的 PostgreSQL 数据湖与 Iceberg 集成扩展 |
| [`pg_extension_base`](/ext/e/pg_extension_base) | [`pg_extension_updater`](/ext/e/pg_extension_updater) [`pg_lake_engine`](/ext/e/pg_lake_engine) | Snowflake 提供的 PostgreSQL 扩展开发基础设施，支持库预加载、扩展生命周期后台工作进程和依赖管理 |
| [`pg_map`](/ext/e/pg_map) | [`pg_lake_engine`](/ext/e/pg_lake_engine) | pg_lake 内置并依赖的 PostgreSQL Map 数据类型。 |
| [`pg_lake_engine`](/ext/e/pg_lake_engine) | [`pg_lake_copy`](/ext/e/pg_lake_copy) [`pg_lake_iceberg`](/ext/e/pg_lake_iceberg) [`pg_lake_table`](/ext/e/pg_lake_table) | 用于数据湖查询的查询引擎 |
| [`pg_lake_iceberg`](/ext/e/pg_lake_iceberg) | [`pg_lake_copy`](/ext/e/pg_lake_copy) [`pg_lake_table`](/ext/e/pg_lake_table) | PostgreSQL 中的 Iceberg 实现 |
| [`pg_lake_table`](/ext/e/pg_lake_table) | [`pg_lake`](/ext/e/pg_lake) [`pg_lake_copy`](/ext/e/pg_lake_copy) | 数据湖表和 Iceberg 表 |
| [`pg_lake_copy`](/ext/e/pg_lake_copy) | [`pg_lake`](/ext/e/pg_lake) | 在 PostgreSQL 与对象存储数据湖文件之间执行 COPY 的扩展 |
| [`tablefunc`](/ext/e/tablefunc) | [`pg4ml`](/ext/e/pg4ml) | 交叉表函数 |
| [`pgq`](/ext/e/pgq) | [`pgq_node`](/ext/e/pgq_node) | 通用队列的PG实现 |
| [`pgmq`](/ext/e/pgmq) | [`fsm_core`](/ext/e/fsm_core) [`pg_later`](/ext/e/pg_later) [`vectorize`](/ext/e/vectorize) | 基于Postgres实现类似AWS SQS/RSMQ的消息队列 |
| [`pg_statecharts`](/ext/e/pg_statecharts) | [`pg_statecharts_dev`](/ext/e/pg_statecharts_dev) | 层次状态机与事务性事件处理 |
| [`pg_lion`](/ext/e/pg_lion) | [`pg_lion_citext`](/ext/e/pg_lion_citext) [`pg_lion_vector`](/ext/e/pg_lion_vector) | 用于过滤、计数与聚合的 Roaring 位图倒排索引 |
| [`hypopg`](/ext/e/hypopg) | [`index_advisor`](/ext/e/index_advisor) | 假设索引，用于创建一个虚拟索引检验执行计划 |
| [`pg_variables`](/ext/e/pg_variables) | [`pgelog`](/ext/e/pgelog) | 提供标量、数组和记录类型的会话变量 |
| [`omni_cloudevents`](/ext/e/omni_cloudevents) | [`omni_email`](/ext/e/omni_email) [`omni_schema`](/ext/e/omni_schema) [`omni_test`](/ext/e/omni_test) | Omnigres CloudEvents 支持 |
| [`omni_http`](/ext/e/omni_http) | [`omni_httpc`](/ext/e/omni_httpc) [`omni_httpd`](/ext/e/omni_httpd) | Omnigres 基本HTTP类型 |
| [`omni_httpc`](/ext/e/omni_httpc) | [`omni_aws`](/ext/e/omni_aws) [`omni_containers`](/ext/e/omni_containers) [`omni_kube`](/ext/e/omni_kube) | Omnigres HTTP客户端 |
| [`omni_httpd`](/ext/e/omni_httpd) | [`omni_rest`](/ext/e/omni_rest) [`omni_session`](/ext/e/omni_session) | Omnigres HTTP服务器 |
| [`omni_id`](/ext/e/omni_id) | [`omni_auth`](/ext/e/omni_auth) [`omni_email`](/ext/e/omni_email) [`omni_ledger`](/ext/e/omni_ledger) [`omni_session`](/ext/e/omni_session) | Omnigres ID身份数据类型 |
| [`omni_os`](/ext/e/omni_os) | [`omni_credentials`](/ext/e/omni_credentials) | Omnigres 操作系统集成模块 |
| [`omni_polyfill`](/ext/e/omni_polyfill) | [`omni_auth`](/ext/e/omni_auth) [`omni_email`](/ext/e/omni_email) [`omni_ledger`](/ext/e/omni_ledger) [`omni_schema`](/ext/e/omni_schema) [`omni_session`](/ext/e/omni_session) | Omnigres Postgres多态API |
| [`omni_sql`](/ext/e/omni_sql) | [`omni_rest`](/ext/e/omni_rest) [`omni_schema`](/ext/e/omni_schema) | Omnigres SQL编程组件 |
| [`omni_types`](/ext/e/omni_types) | [`omni_auth`](/ext/e/omni_auth) [`omni_httpc`](/ext/e/omni_httpc) [`omni_httpd`](/ext/e/omni_httpd) [`omni_schema`](/ext/e/omni_schema) | Omnigres 高级数据类型模块 |
| [`omni_var`](/ext/e/omni_var) | [`omni_kube`](/ext/e/omni_kube) [`omni_rest`](/ext/e/omni_rest) [`omni_session`](/ext/e/omni_session) | Omnigres 局部变量模块 |
| [`omni_vfs`](/ext/e/omni_vfs) | [`omni_schema`](/ext/e/omni_schema) | Omnigres 虚拟文件系统 |
| [`omni_vfs_types_v1`](/ext/e/omni_vfs_types_v1) | [`omni_vfs`](/ext/e/omni_vfs) | Omnigres 虚拟文件系统（v1） |
| [`omni_web`](/ext/e/omni_web) | [`omni_aws`](/ext/e/omni_aws) [`omni_cloudevents`](/ext/e/omni_cloudevents) [`omni_containers`](/ext/e/omni_containers) [`omni_kube`](/ext/e/omni_kube) [`omni_rest`](/ext/e/omni_rest) [`omni_session`](/ext/e/omni_session) | Omnigres Web工具箱 |
| [`omni_xml`](/ext/e/omni_xml) | [`omni_aws`](/ext/e/omni_aws) | Omnigres XML工具包 |
| [`omni_yaml`](/ext/e/omni_yaml) | [`omni_kube`](/ext/e/omni_kube) [`omni_schema`](/ext/e/omni_schema) | Omnigres YAML工具包 |
| [`pg_plan_advice`](/ext/e/pg_plan_advice) | [`pg_stash_advice`](/ext/e/pg_stash_advice) | 使用计划建议描述、复现并约束查询执行计划 |
| [`pllua`](/ext/e/pllua) | [`hstore_pllua`](/ext/e/hstore_pllua) | Lua 程序语言 |
| [`plluau`](/ext/e/plluau) | [`hstore_plluau`](/ext/e/hstore_plluau) | Lua 程序语言（不受信任的） |
| [`plr`](/ext/e/plr) | [`fbsql`](/ext/e/fbsql) | 从数据库中加载R语言解释器并执行R脚本 |
| [`plruby`](/ext/e/plruby) | [`hstore_plruby`](/ext/e/hstore_plruby) [`jsonb_plruby`](/ext/e/jsonb_plruby) [`ltree_plruby`](/ext/e/ltree_plruby) | 将 MRI Ruby 嵌入 PostgreSQL，提供非可信过程语言 |
| [`pgtap`](/ext/e/pgtap) | [`pgsqlmock`](/ext/e/pgsqlmock) | PostgreSQL单元测试框架 |
| [`plperl`](/ext/e/plperl) | [`bool_plperl`](/ext/e/bool_plperl) [`hstore_plperl`](/ext/e/hstore_plperl) [`jsonb_plperl`](/ext/e/jsonb_plperl) [`sparql`](/ext/e/sparql) | PL/Perl 存储过程语言 |
| [`plperlu`](/ext/e/plperlu) | [`bool_plperlu`](/ext/e/bool_plperlu) [`hstore_plperlu`](/ext/e/hstore_plperlu) [`jsonb_plperlu`](/ext/e/jsonb_plperlu) [`pg_utl_smtp`](/ext/e/pg_utl_smtp) [`sparql`](/ext/e/sparql) | PL/PerlU 存储过程语言（未受信/高权限） |
| [`plpgsql`](/ext/e/plpgsql) | [`biscuit`](/ext/e/biscuit) [`cat_tools`](/ext/e/cat_tools) [`currency`](/ext/e/currency) [`data_historization`](/ext/e/data_historization) [`db2fce`](/ext/e/db2fce) [`ddl_historization`](/ext/e/ddl_historization) [`pg4ml`](/ext/e/pg4ml) [`pg_accumulator`](/ext/e/pg_accumulator) [`pg_column_tetris`](/ext/e/pg_column_tetris) [`pg_drop_events`](/ext/e/pg_drop_events) [`pg_fsql`](/ext/e/pg_fsql) [`pg_lake_iceberg`](/ext/e/pg_lake_iceberg) [`pg_partman`](/ext/e/pg_partman) [`pg_profile`](/ext/e/pg_profile) [`pg_statviz`](/ext/e/pg_statviz) [`pg_upless`](/ext/e/pg_upless) [`pgh_consistency`](/ext/e/pgh_consistency) [`pgh_hgm`](/ext/e/pgh_hgm) [`pgh_output`](/ext/e/pgh_output) [`pgh_output_en_au`](/ext/e/pgh_output_en_au) [`pgh_output_pt_br`](/ext/e/pgh_output_pt_br) [`pgh_raster`](/ext/e/pgh_raster) [`pghydro`](/ext/e/pghydro) [`pgrouting`](/ext/e/pgrouting) [`pgsqlmock`](/ext/e/pgsqlmock) [`pgtap`](/ext/e/pgtap) [`pgtelemetry`](/ext/e/pgtelemetry) [`plpgsql_check`](/ext/e/plpgsql_check) [`plpgsql_wrap`](/ext/e/plpgsql_wrap) [`powa`](/ext/e/powa) [`table_version`](/ext/e/table_version) [`unit`](/ext/e/unit) | PL/pgSQL 程序设计语言 |
| [`plpython3u`](/ext/e/plpython3u) | [`faker`](/ext/e/faker) [`hstore_plpython3u`](/ext/e/hstore_plpython3u) [`jev`](/ext/e/jev) [`jsonb_plpython3u`](/ext/e/jsonb_plpython3u) [`ltree_plpython3u`](/ext/e/ltree_plpython3u) [`omni_python`](/ext/e/omni_python) [`pg4ml`](/ext/e/pg4ml) | PL/Python3 存储过程语言（未受信/高权限） |
| [`roaringbitmap`](/ext/e/roaringbitmap) | [`pgfaceting`](/ext/e/pgfaceting) | 支持RoaringBitmap数据类型 |
| [`pg_xenophile`](/ext/e/pg_xenophile) | [`l10n_table_dependent_extension`](/ext/e/l10n_table_dependent_extension) | PostgreSQL i8n与l10n工具包 |
| [`ip4r`](/ext/e/ip4r) | [`geoip`](/ext/e/geoip) | PostgreSQL 的 IPv4/v6 和 IPv4/v6 范围索引类型 |
| [`cube`](/ext/e/cube) | [`earthdistance`](/ext/e/earthdistance) [`pg4ml`](/ext/e/pg4ml) | 用于存储多维立方体的数据类型 |
| [`ltree`](/ext/e/ltree) | [`fsm_core`](/ext/e/fsm_core) [`ltree_plpython3u`](/ext/e/ltree_plpython3u) [`ltree_plruby`](/ext/e/ltree_plruby) [`pg_statecharts`](/ext/e/pg_statecharts) | 用于表示分层树状结构的数据类型 |
| [`hstore`](/ext/e/hstore) | [`hstore_pllua`](/ext/e/hstore_pllua) [`hstore_plluau`](/ext/e/hstore_plluau) [`hstore_plperl`](/ext/e/hstore_plperl) [`hstore_plperlu`](/ext/e/hstore_plperlu) [`hstore_plpython3u`](/ext/e/hstore_plpython3u) [`hstore_plruby`](/ext/e/hstore_plruby) [`pg_auditor`](/ext/e/pg_auditor) [`pg_readme`](/ext/e/pg_readme) [`pg_xenophile`](/ext/e/pg_xenophile) | 用于存储（键，值）对集合的数据类型 |
| [`citext`](/ext/e/citext) | [`pg_lion_citext`](/ext/e/pg_lion_citext) | 提供大小写不敏感的字符串类型 |
| [`http`](/ext/e/http) | [`pgmb`](/ext/e/pgmb) | HTTP客户端，允许在数据库内收发HTTP请求 (supabase) |
| [`ddl_historization`](/ext/e/ddl_historization) | [`schedoc`](/ext/e/schedoc) | 用SQL将所有DDL变更写入到数据库表中 |
| [`tsm_system_rows`](/ext/e/tsm_system_rows) | [`documentdb`](/ext/e/documentdb) | 接受行数限制的 TABLESAMPLE 方法 |
| [`uuid-ossp`](/ext/e/uuid-ossp) | [`babelfishpg_tsql`](/ext/e/babelfishpg_tsql) [`provsql`](/ext/e/provsql) | 生成通用唯一标识符（UUIDs） |
| [`btree_gist`](/ext/e/btree_gist) | [`emaj`](/ext/e/emaj) [`omni_auth`](/ext/e/omni_auth) [`periods`](/ext/e/periods) [`pg_lake_table`](/ext/e/pg_lake_table) [`pgautofailover`](/ext/e/pgautofailover) [`powa`](/ext/e/powa) | 用GiST索引常见数据类型 |
| [`unaccent`](/ext/e/unaccent) | [`textsearch_intl`](/ext/e/textsearch_intl) | 删除重音的文本搜索字典 |
| [`pg_living_assertions`](/ext/e/pg_living_assertions) | [`pg_grammar_guard`](/ext/e/pg_grammar_guard) | 保存可执行 SQL 检查、核验日期和断言变更历史 |
| [`pg_prewarm`](/ext/e/pg_prewarm) | [`pgcozy`](/ext/e/pgcozy) | 预热关系数据 |
| [`pgfr_record`](/ext/e/pgfr_record) | [`pgfr_analyze`](/ext/e/pgfr_analyze) | 基于 pg_cron 的服务端 PostgreSQL 性能飞行记录器 |
| [`pgnodemx`](/ext/e/pgnodemx) | [`pg_proctab`](/ext/e/pg_proctab) | 使用SQL查询获取操作系统指标 |
| [`pg_buffercache`](/ext/e/pg_buffercache) | [`pgcozy`](/ext/e/pgcozy) | 检查共享缓冲区缓存 |
| [`pg_stat_statements`](/ext/e/pg_stat_statements) | [`pg_stat_kcache`](/ext/e/pg_stat_kcache) [`pgtelemetry`](/ext/e/pgtelemetry) [`powa`](/ext/e/powa) | 跟踪所有执行的 SQL 语句的计划和执行统计信息 |
| [`pgcrypto`](/ext/e/pgcrypto) | [`column_encrypt`](/ext/e/column_encrypt) [`omni_auth`](/ext/e/omni_auth) [`omni_aws`](/ext/e/omni_aws) [`omni_credentials`](/ext/e/omni_credentials) [`omni_rest`](/ext/e/omni_rest) [`pg_dispatch`](/ext/e/pg_dispatch) [`pgcryptokey`](/ext/e/pgcryptokey) [`pgjwt`](/ext/e/pgjwt) | 实用加解密函数 |
| [`dblink`](/ext/e/dblink) | [`emaj`](/ext/e/emaj) [`mimeo`](/ext/e/mimeo) [`omni_schema`](/ext/e/omni_schema) [`omni_test`](/ext/e/omni_test) [`omni_vfs`](/ext/e/omni_vfs) [`pg_jobmon`](/ext/e/pg_jobmon) [`pg_profile`](/ext/e/pg_profile) [`pgbouncer_fdw`](/ext/e/pgbouncer_fdw) [`pgelog`](/ext/e/pgelog) | 从数据库内连接到其他 PostgreSQL 数据库 |
| [`file_fdw`](/ext/e/file_fdw) | [`pg_sqlog`](/ext/e/pg_sqlog) | 访问外部文件的外部数据包装器 |
| [`postgres_fdw`](/ext/e/postgres_fdw) | [`omni_schema`](/ext/e/omni_schema) | 用于远程 PostgreSQL 服务器的外部数据包装器 |
| [`documentdb`](/ext/e/documentdb) | [`documentdb_extended_rum`](/ext/e/documentdb_extended_rum) | 微软DocumentDB的API层 |
| [`documentdb_core`](/ext/e/documentdb_core) | [`documentdb`](/ext/e/documentdb) | 微软DocumentDB的核心API层实现 |
| [`ivorysql_ora`](/ext/e/ivorysql_ora) | [`ora_btree_gin`](/ext/e/ora_btree_gin) [`ora_btree_gist`](/ext/e/ora_btree_gist) | Oracle 兼容扩展 |
| [`babelfishpg_common`](/ext/e/babelfishpg_common) | [`babelfishpg_tsql`](/ext/e/babelfishpg_tsql) | SQL Server 数据类型兼容扩展 |
| [`babelfishpg_tsql`](/ext/e/babelfishpg_tsql) | [`babelfishpg_tds`](/ext/e/babelfishpg_tds) | SQL Server SQL语法兼容性扩展 |
| [`pglogical`](/ext/e/pglogical) | [`pgl_ddl_deploy`](/ext/e/pgl_ddl_deploy) [`pglogical_ticker`](/ext/e/pglogical_ticker) | PostgreSQL逻辑复制：三方扩展实现 |
{.ext-table .wide .expand}
