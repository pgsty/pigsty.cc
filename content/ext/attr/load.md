---
title: "动态加载"
linkTitle: "动态加载"
description: "需要动态加载的 PostgreSQL 扩展"
weight: 10
---

以下 **138** 个扩展需要在 [`shared_preload_libraries`](https://www.postgresql.org/docs/current/runtime-config-client.html#GUC-SHARED-PRELOAD-LIBRARIES) 中动态加载，才能正常使用。

也就是说，您需要修改 PostgreSQL 配置文件 `postgresql.conf` 中的 [`shared_preload_libraries`](https://www.postgresql.org/docs/current/runtime-config-client.html#GUC-SHARED-PRELOAD-LIBRARIES) 参数，将扩展的库名添加进去，然后重启数据库才能生效。

| **扩展名** | **动态库名** | **描述** |
|:-----------|:-------------|:---------|
| [`timescaledb`](/ext/e/timescaledb) | `timescaledb` | 时序数据库扩展插件 |
| [`pg_cron`](/ext/e/pg_cron) | `pg_cron` | 定时任务调度器 |
| [`pg_task`](/ext/e/pg_task) | `pg_task` | 在特定时间点在后台执行SQL命令 |
| [`pg_later`](/ext/e/pg_later) | `pg_later` | 执行查询，并在稍后异步获取查询结果 |
| [`mobilitydb`](/ext/e/mobilitydb) | `postgis-3` | MobilityDB 地理空间轨迹数据管理与分析平台 |
| [`vchord`](/ext/e/vchord) | `vchord` | 使用Rust重写的高性能向量扩展 |
| [`vectorize`](/ext/e/vectorize) | `vectorize` | 在PostgreSQL中封装RAG向量检索服务 |
| [`pgml`](/ext/e/pgml) | `pgml` | PostgresML：用SQL运行机器学习算法并训练模型 |
| [`pg_search`](/ext/e/pg_search) | `pg_search` | 使用 BM25 的 PostgreSQL 全文、分面与混合检索扩展 |
| [`pg_bigm`](/ext/e/pg_bigm) | `pg_bigm` | 基于二字组的多语言全文检索扩展 |
| [`pg_bestmatch`](/ext/e/pg_bestmatch) | `pg_bestmatch` | 在数据库内生成BM25稀疏向量 |
| [`vchord_bm25`](/ext/e/vchord_bm25) | `vchord_bm25` | BM25排序算法 |
| [`pg_tokenizer`](/ext/e/pg_tokenizer) | `pg_tokenizer` | 用于全文检索的分词器 |
| [`pg_textsearch`](/ext/e/pg_textsearch) | `pg_textsearch` | 带有BM25排序的全文搜索扩展 |
| [`citus`](/ext/e/citus) | `citus` | 将 PostgreSQL 横向扩展为分布式数据库 |
| [`pg_duckdb`](/ext/e/pg_duckdb) | `pg_duckdb` | 在PostgreSQL中的嵌入式DuckDB扩展 |
| [`pg_mooncake`](/ext/e/pg_mooncake) | `pg_mooncake` | PostgreSQL列式存储表 |
| [`storage_engine`](/ext/e/storage_engine) | `storage_engine` | 带向量化执行的 colcompress 与 rowcompress 表访问方法 |
| [`pg_parquet`](/ext/e/pg_parquet) | `pg_parquet` | 在PostgreSQL与本地/S3中的Parquet文件复制数据 |
| [`pg_ducklake`](/ext/e/pg_ducklake) | `pg_ducklake` | 基于 DuckDB 与 Parquet 的 DuckLake 湖仓一体扩展 |
| [`pg_strom`](/ext/e/pg_strom) | `pg_strom` | 使用GPU与NVMe加速大数据处理 |
| [`pg_orca`](/ext/e/pg_orca) | `pg_orca` | PostgreSQL ORCA 查询优化器扩展 |
| [`pg_sorted_heap`](/ext/e/pg_sorted_heap) | `pg_sorted_heap` | 带 zone map 剪枝和内置向量搜索的有序堆表访问方法 |
| [`pg_lake`](/ext/e/pg_lake) | `pg_extension_base` | Snowflake 开源的 PostgreSQL 数据湖与 Iceberg 集成扩展 |
| [`pg_extension_base`](/ext/e/pg_extension_base) | `pg_extension_base` | Snowflake 提供的 PostgreSQL 扩展开发基础设施，支持库预加载、扩展生命周期后台工作进程和依赖管理 |
| [`pg_extension_updater`](/ext/e/pg_extension_updater) | `pg_extension_base` | 在数据库启动时自动执行 ALTER EXTENSION UPDATE 的扩展更新器 |
| [`pg_lake_engine`](/ext/e/pg_lake_engine) | `pg_extension_base` | 用于数据湖查询的查询引擎 |
| [`pg_lake_table`](/ext/e/pg_lake_table) | `pg_extension_base` | 数据湖表和 Iceberg 表 |
| [`pg_lake_copy`](/ext/e/pg_lake_copy) | `pg_extension_base` | 在 PostgreSQL 与对象存储数据湖文件之间执行 COPY 的扩展 |
| [`pg_lake_spatial`](/ext/e/pg_lake_spatial) | `pg_extension_base` | 通过 PostGIS 与基于 GDAL 的流程为 pg_lake 增加地理空间文件格式和空间函数支持。 |
| [`age`](/ext/e/age) | `age` | Apache AGE，图数据库扩展 （Deb可用） |
| [`onesparse`](/ext/e/onesparse) | `onesparse` | PostgreSQL 18 的稀疏线性代数与图算法扩展 |
| [`pgrdf`](/ext/e/pgrdf) | `pgrdf` | PostgreSQL 内 RDF、SPARQL、SHACL 与 OWL 推理扩展 |
| [`ulak`](/ext/e/ulak) | `ulak` | 支持可靠异步投递的 PostgreSQL 事务型 Outbox 扩展 |
| [`pg_ttl_index`](/ext/e/pg_ttl_index) | `pg_ttl_index` | 基于TTL索引的自动数据过期清理 |
| [`pg_hint_plan`](/ext/e/pg_hint_plan) | `pg_hint_plan` | 添加强制指定执行计划的能力 |
| [`plan_filter`](/ext/e/plan_filter) | `plan_filter` | 基于计划估算成本的语句与事务负载保护 |
| [`pg_ivm`](/ext/e/pg_ivm) | `pg_ivm` | 增量维护的物化视图 |
| [`pg_trickle`](/ext/e/pg_trickle) | `pg_trickle` | 为 PostgreSQL 提供流式表与差分视图维护 |
| [`pg_durable`](/ext/e/pg_durable) | `pg_durable` | PostgreSQL 内的 SQL 原生持久化工作流编排扩展 |
| [`pg_disorder`](/ext/e/pg_disorder) | `pg_disorder` | 扰动无 ORDER BY 查询的行序以暴露依赖隐式顺序的测试 |
| [`pg_local_cache`](/ext/e/pg_local_cache) | `pg_local_cache` | 通过 RESP2 MGET 提供 PostgreSQL 主键整行读取的事务感知共享内存缓存 |
| [`pg_kv`](/ext/e/pg_kv) | `pg_kv` | 共享内存键值缓存、令牌桶限流与有序集合。 |
| [`provsql`](/ext/e/provsql) | `provsql` | PostgreSQL 半环溯源、概率与不确定性管理扩展 |
| [`orioledb`](/ext/e/orioledb) | `orioledb` | OrioleDB，下一代事务处理引擎 |
| [`omni`](/ext/e/omni) | `omni--0.2.14.so` | PostgreSQL即平台，Omnigres主扩展与加载器 |
| [`pg_plan_advice`](/ext/e/pg_plan_advice) | `pg_plan_advice` | 使用计划建议描述、复现并约束查询执行计划 |
| [`pg_stash_advice`](/ext/e/pg_stash_advice) | `pg_stash_advice` | 按查询 ID 存储并自动应用执行计划建议 |
| [`pg_tle`](/ext/e/pg_tle) | `pg_tle` | AWS 可信语言扩展 |
| [`pldbgapi`](/ext/e/pldbgapi) | `$libdir/plugin_debugger` | 用于调试 PL/pgSQL 函数的服务器端支持 |
| [`plprofiler`](/ext/e/plprofiler) | `plprofiler` | 剖析 PL/pgSQL 函数 |
| [`pg_regresql`](/ext/e/pg_regresql) | `pg_regresql` | 用 pg_class 统计信息替代物理文件大小参与查询规划 |
| [`pglite_fusion`](/ext/e/pglite_fusion) | `pglite_fusion` | 在PG表中嵌入SQLite数据库作为数据类型 |
| [`pg_net`](/ext/e/pg_net) | `pg_net` | 用 SQL 进行异步非阻塞HTTP/HTTPS 请求的扩展 (supabase) |
| [`pg_rewrite`](/ext/e/pg_rewrite) | `pg_rewrite` | 在线重写整表，不阻塞读写 |
| [`pg_query_rewrite`](/ext/e/pg_query_rewrite) | `pg_query_rewrite` | 按预定义规则将指定 SQL 语句转换为另一条 SQL 语句 |
| [`pg_squeeze`](/ext/e/pg_squeeze) | `pg_squeeze` | 从关系中删除未使用空间 |
| [`pg_readonly`](/ext/e/pg_readonly) | `pg_readonly` | 将集群设置为只读 |
| [`pgautofailover`](/ext/e/pgautofailover) | `pgautofailover` | PG 自动故障迁移 |
| [`pg_crash`](/ext/e/pg_crash) | `pg_crash` | 向数据库进程随机发送信号模拟故障 |
| [`qos`](/ext/e/qos) | `qos` | PostgreSQL QoS 资源治理扩展（会话与查询限流/隔离） |
| [`pg_pathcheck`](/ext/e/pg_pathcheck) | `pg_pathcheck` | 校验 planner Path 树，诊断已释放或损坏的内存引用 |
| [`pgdisablelogerror`](/ext/e/pgdisablelogerror) | `$libdir/pgdisablelogerror` | 按 SQLSTATE 错误码禁止部分错误写入 PostgreSQL 服务器日志。 |
| [`online_advisor`](/ext/e/online_advisor) | `online_advisor` | 在线建议缺失索引、扩展统计信息与预备语句 |
| [`pg_savior`](/ext/e/pg_savior) | `pg_savior` | 拦截无 WHERE 的 UPDATE/DELETE 与高风险 DDL，防止误操作导致数据丢失 |
| [`pg_circuit`](/ext/e/pg_circuit) | `pg_circuit` | 针对危险 SQL 语句提供运行时观察、告警和拦截 |
| [`safeupdate`](/ext/e/safeupdate) | `safeupdate` | 强制在 UPDATE 和 DELETE 时提供 Where 条件 |
| [`pg_strict`](/ext/e/pg_strict) | `pg_strict` | 防止不带WHERE条件的危险UPDATE和DELETE操作 |
| [`pg_prewarm`](/ext/e/pg_prewarm) | `pg_prewarm` | 预热关系数据 |
| [`pg_tracing`](/ext/e/pg_tracing) | `pg_tracing` | PostgreSQL分布式Tracing |
| [`pg_stat_ch`](/ext/e/pg_stat_ch) | `pg_stat_ch` | 将 PostgreSQL 查询遥测实时导出到 ClickHouse |
| [`pg_stat_log`](/ext/e/pg_stat_log) | `$libdir/pg_stat_log` | 按后端类型、数据库、用户、日志级别与 SQLSTATE 统计 PostgreSQL 日志消息。 |
| [`pg_stat_plans`](/ext/e/pg_stat_plans) | `$libdir/pg_stat_plans` | 跟踪查询计划级别的调用次数、执行时间与示例 EXPLAIN 文本。 |
| [`pgmonitor`](/ext/e/pgmonitor) | `pgmonitor_bgw` | 面向外部采集器的指标视图与后台刷新工作进程 |
| [`pg_show_plans`](/ext/e/pg_show_plans) | `pg_show_plans` | 打印所有当前正在运行查询的执行计划 |
| [`pg_stat_kcache`](/ext/e/pg_stat_kcache) | `pg_stat_kcache` | 内核统计信息收集 |
| [`pg_stat_monitor`](/ext/e/pg_stat_monitor) | `pg_stat_monitor` | 提供查询聚合统计、客户端信息、执行计划详细信息和直方图 |
| [`pg_qualstats`](/ext/e/pg_qualstats) | `pg_qualstats` | 收集有关 quals 的统计信息的扩展 |
| [`pg_store_plans`](/ext/e/pg_store_plans) | `pg_store_plans` | 跟踪所有执行的 SQL 语句的计划统计信息 |
| [`pg_track_optimizer`](/ext/e/pg_track_optimizer) | `pg_track_optimizer` | 跟踪规划器决策与实际执行的差距 |
| [`pg_wait_sampling`](/ext/e/pg_wait_sampling) | `pg_wait_sampling` | 基于采样的等待事件统计 |
| [`pg_datasentinel`](/ext/e/pg_datasentinel) | `pg_datasentinel` | PostgreSQL 可观测性与活动监控扩展 |
| [`pgsentinel`](/ext/e/pgsentinel) | `pgsentinel` | 活跃会话历史 |
| [`pgnodemx`](/ext/e/pgnodemx) | `pgnodemx` | 使用SQL查询获取操作系统指标 |
| [`bgw_replstatus`](/ext/e/bgw_replstatus) | `bgw_replstatus` | 用于汇报本机主从状态的后台工作进程 |
| [`pg_relusage`](/ext/e/pg_relusage) | `pg_relusage` | 记录 SQL 语句实际使用的表、视图等关系 |
| [`powa`](/ext/e/powa) | `powa,pg_stat_statements` | PostgreSQL 工作负载分析器-核心 |
| [`pg_overexplain`](/ext/e/pg_overexplain) | `pg_overexplain` | 允许 EXPLAIN 转储更多详细 |
| [`auto_explain`](/ext/e/auto_explain) | `auto_explain` | 提供一种自动记录执行计划的手段 |
| [`pg_stat_statements`](/ext/e/pg_stat_statements) | `pg_stat_statements` | 跟踪所有执行的 SQL 语句的计划和执行统计信息 |
| [`passwordcheck_cracklib`](/ext/e/passwordcheck_cracklib) | `$libdir/passwordcheck_cracklib` | 使用cracklib加固PG用户密码 |
| [`supautils`](/ext/e/supautils) | `supautils` | 用于在云环境中确保数据库集群的安全 |
| [`pgsodium`](/ext/e/pgsodium) | `pgsodium` | libsodium 加密函数、密钥管理与透明列加密 |
| [`column_encrypt`](/ext/e/column_encrypt) | `column_encrypt` | 透明列级加密扩展，提供 encrypted_text 与 encrypted_bytea 类型 |
| [`encsearch`](/ext/e/encsearch) | `encsearch` | 使用 AEAD 加密与盲索引的实验性密文文本搜索 |
| [`passwordpolicy`](/ext/e/passwordpolicy) | `$libdir/passwordpolicy` | 可动态配置的 PostgreSQL 密码复杂度检查扩展。 |
| [`anon`](/ext/e/anon) | `anon` | 数据匿名化处理工具 |
| [`pgaudit`](/ext/e/pgaudit) | `pgaudit` | 提供审计功能 |
| [`pgauditlogtofile`](/ext/e/pgauditlogtofile) | `pgauditlogtofile` | pgAudit 子扩展，将审计日志写入单独的文件中 |
| [`pg_roast`](/ext/e/pg_roast) | `pg_roast` | 覆盖模式设计、安全配置、运行健康与查询行为的数据库审计器 |
| [`logerrors`](/ext/e/logerrors) | `logerrors` | 用于收集日志文件中消息统计信息的函数 |
| [`pg_auth_mon`](/ext/e/pg_auth_mon) | `pg_auth_mon` | 监控每个用户的连接尝试 |
| [`pg_oidc_validator`](/ext/e/pg_oidc_validator) | `pg_oidc_validator` | PostgreSQL 18 OAuth 与 OIDC 令牌验证模块 |
| [`oidc_validator`](/ext/e/oidc_validator) | `oidc_validator` | 用于 PostgreSQL OAuth 认证的 OIDC Bearer 令牌验证模块 |
| [`credcheck`](/ext/e/credcheck) | `credcheck` | 明文凭证检查器 |
| [`set_user`](/ext/e/set_user) | `set_user` | 增加了日志记录的 SET ROLE |
| [`pg_snakeoil`](/ext/e/pg_snakeoil) | `pg_snakeoil` | 基于 ClamAV 的 PostgreSQL 反病毒扩展 |
| [`pgextwlist`](/ext/e/pgextwlist) | `pgextwlist` | PostgreSQL扩展白名单功能 |
| [`pg_command_fw`](/ext/e/pg_command_fw) | `pg_command_fw` | PostgreSQL 的 DDL 与 utility 命令防火墙 |
| [`noset`](/ext/e/noset) | `noset` | 阻止非超级用户使用SET/RESET设置变量 |
| [`block_copy_command`](/ext/e/block_copy_command) | `block_copy_command` | 通过可配置的 ProcessUtility hook 阻止 COPY 命令 |
| [`pg_kpart`](/ext/e/pg_kpart) | `pg_kpart` | 防止全分区扫描并限制创建分区的时间窗口 |
| [`pg_agent_gate`](/ext/e/pg_agent_gate) | `pg_agent_gate` | 为 Agent 数据库角色提供 SQL 提议、校验、受控执行与人工审批。 |
| [`pg_tde`](/ext/e/pg_tde) | `pg_tde` | Percona 透明加密存储引擎 |
| [`pg_vault_tde`](/ext/e/pg_vault_tde) | `pg_vault_tde` | 通过自定义表与索引访问方法为 PostgreSQL 提供透明数据加密 |
| [`sepgsql`](/ext/e/sepgsql) | `sepgsql` | 基于SELinux标签的强制访问控制 |
| [`auth_delay`](/ext/e/auth_delay) | `auth_delay` | 在返回认证失败前暂停一会，避免爆破 |
| [`passwordcheck`](/ext/e/passwordcheck) | `$libdir/passwordcheck` | 用于强制拒绝修改弱密码的扩展 |
| [`documentdb`](/ext/e/documentdb) | `pg_cron,pg_documentdb_core,pg_documentdb` | 微软DocumentDB的API层 |
| [`documentdb_core`](/ext/e/documentdb_core) | `pg_documentdb_core` | 微软DocumentDB的核心API层实现 |
| [`documentdb_extended_rum`](/ext/e/documentdb_extended_rum) | `pg_documentdb_extended_rum` | DocumentDB扩展RUM索引访问方法 |
| [`pgtt`](/ext/e/pgtt) | `pgtt` | 类似Oracle的全局临时表功能 |
| [`pg_statement_rollback`](/ext/e/pg_statement_rollback) | `pg_statement_rollback` | 在服务端提供类似Oracle/DB2的语句级回滚能力 |
| [`pg_dbms_job`](/ext/e/pg_dbms_job) | `pg_dbms_job` | 添加 Oracle DBMS_JOB 兼容性支持的扩展 |
| [`pg_dbms_errlog`](/ext/e/pg_dbms_errlog) | `pg_dbms_errlog` | 模仿 Oracle DBMS_ERRLOG 模块来记录特定表的DML错误 |
| [`babelfishpg_tds`](/ext/e/babelfishpg_tds) | `babelfishpg_tds` | SQL Server TDS线缆协议兼容扩展 |
| [`aux_mysql`](/ext/e/aux_mysql) | `aux_mysql` | MySQL兼容辅助扩展模块 |
| [`pgs3`](/ext/e/pgs3) | `pgs3` | 在 PostgreSQL 内实现的 S3 兼容对象存储端点 |
| [`kafgres`](/ext/e/kafgres) | `kafgres` | 在 PostgreSQL 中运行 Kafka 协议消息代理 |
| [`pglogical`](/ext/e/pglogical) | `pglogical` | PostgreSQL逻辑复制：三方扩展实现 |
| [`pglogical_ticker`](/ext/e/pglogical_ticker) | `pglogical_ticker` | pglogical复制延迟以秒计的精确视图 |
| [`pg_failover_slots`](/ext/e/pg_failover_slots) | `pg_failover_slots` | 在Failover过程中保留复制槽 |
| [`pgactive`](/ext/e/pgactive) | `pgactive` | PostgreSQL多主逻辑复制 |
| [`spock`](/ext/e/spock) | `spock` | PostgreSQL 多主逻辑复制扩展 |
| [`pgclone`](/ext/e/pgclone) | `pgclone` | 在不同环境间克隆 PostgreSQL 数据库、模式、表和函数 |
| [`pgmqtt`](/ext/e/pgmqtt) | `pgmqtt` | PostgreSQL 的 CDC 到 MQTT 代理扩展 |
| [`decoderbufs`](/ext/e/decoderbufs) | `decoderbufs` | 将WAL逻辑解码为ProtocolBuffer协议的消息 |
| [`repmgr`](/ext/e/repmgr) | `repmgr` | PostgreSQL复制管理组件 |
{.ext-table .wide .expand}
