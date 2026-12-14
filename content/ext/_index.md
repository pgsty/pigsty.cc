---
title: PG 扩展目录
linkTitle: PG 扩展目录
icon: fas fa-puzzle-piece
description: >
  扩展是 PostgreSQL 的灵魂所在，Pigsty 制作、打包、收录并整合了 636 个 PG 生态扩展，供用户开箱即用。
weight: 100
outputs:
  - HTML
cascade:
  type: docs
  outputs:
    - HTML
---

Pigsty 提供了以下三样基础设施，帮助用户更好的利用 PostgreSQL 扩展生态系统的协同超能力：

- [**已打包扩展目录**](/ext/list)：查阅 [**636 个已打包扩展**](/ext/list) 的详细信息，使用方法，元数据，下载链接与文档
- [**扩展仓库**](/docs/repo/pgsql)：获取预先打包的 RPM/DEB 二进制包，在 [**16 种 Linux 平台组合**](/ext/os) 上可用
- [**包管理器**](https://pig.pgsty.com/zh)：使用 [**`pig`**](https://pig.pgsty.com/zh) 命令行工具，屏蔽复杂度与操作系统与架构差异

```bash
curl -fsSL https://repo.pigsty.cc/pig | bash  # 安装 pig 命令行工具
pig repo add pigsty pgdg -u                   # 在您的 Linux 发行版上配置软件仓库
pig install pg18                              # 从 PGDG 官方仓库安装 PostgreSQL 18 内核包
pig install pg_duckdb -v 18                   # 例：针对 PG 18 安装 pg_duckdb
```

一切都皆可用 PostgreSQL 解决！请参阅我们的博客文章：[**PostgreSQL 正在吞噬数据库世界！**](/blog/pg/pg-eat-db-world)

![Pigsty PostgreSQL 扩展生态系统](/img/pigsty/ecosystem.png)

--------

## 核心特点

- **数量**：**636 个已打包扩展**，含 73 个 contrib 扩展。其余扩展按主扩展归并为 465 个独立包族。
- **质量**：原生 Linux RPM/DEB 包，完全兼容 PGDG 打包规范
- **易用**：提供包管理器 [**`pig`**](https://pig.pgsty.com/zh)，屏蔽操作系统与架构差异，开箱即用
- **兼容**：扩展完全兼容 PGDG 打包规范，可与 PGDG 仓库无缝混用
- **分发**：由 Cloudflare CDN 进行全球仓库分发，提供国内 CDN 加速
- **开源**：完全开源，提供便利的构建工具，免费对公众提供服务的软件基础设施


--------

## 扩展统计

本页采用 [**PGEXT 1.11.0**](https://github.com/pgsty/pgext/tree/v1.11.0/db) 的目录快照。2,954 个收录条目中有 636 个已打包，其中 561 个标注支持 PG19。选择具体版本与架构时，请查 [**平台明细**](/ext/os/)。

| **分类** | **All** | **PGDG** | **PIGSTY** | **CONTRIB** | | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:------:|:------:|:------:|:------:|:------:|:---:|:------:|:------:|:------:|:------:|:------:|
| **ALL** | 636 | 171 | 471 | 73 | | 561 | 628 | 617 | 596 | 561 |
| **EL** | 635 | 145 | 417 | 73 | | 560 | 627 | 616 | 598 | 565 |
| **Debian** | 629 | 114 | 442 | 73 | | 556 | 621 | 610 | 592 | 560 |
{.ext-table .wide .expand}

> **ALL** 行按目录的 `pg_ver` 统计支持各 PG 大版本的扩展数。**EL** 和 **Debian** 行分别按 `rpm_pg` 与 `deb_pg` 统计，后者也包括 Ubuntu。三个字段独立维护，因此某些大版本的 RPM 数会高于 ALL 行。具体平台能否安装，以对应的包矩阵为准。
>
> ALL 行的 PGDG 和 PIGSTY 两列分别统计至少一种包格式由该仓库主要供应的扩展。同一扩展的 RPM 与 DEB 可能来自不同仓库，两列会有重叠。
>
> 详见：[扩展列表](/ext/list)，[RPM 列表](/ext/rpm)，[DEB 列表](/ext/deb)，[归属仓库](/ext/repo)

--------

## 扩展分类


| **分类** | **扩展包** |
|:--|:--|
| <a class="ext-badge ext-badge--cate time" href="/ext/cate/time">TIME</a> | [`timescaledb`](/ext/e/timescaledb)  [`timescaledb_toolkit`](/ext/e/timescaledb_toolkit)  [`pg_timeseries`](/ext/e/timeseries)  [`periods`](/ext/e/periods)  [`temporal_tables`](/ext/e/temporal_tables)  [`emaj`](/ext/e/emaj)  [`table_version`](/ext/e/table_version)  [`pg_cron`](/ext/e/pg_cron)  [`pg_task`](/ext/e/pg_task)  [`pg_later`](/ext/e/pg_later)  [`pg_dispatch`](/ext/e/pg_dispatch)  [`pg_background`](/ext/e/pg_background)  [`pg_when`](/ext/e/pg_when)  [`edtf_postgres`](/ext/e/edtf_postgres)  [`pg_stl`](/ext/e/pg_stl)  [`cron_utils`](/ext/e/cron_utils) |
| <a class="ext-badge ext-badge--cate gis" href="/ext/cate/gis">GIS</a> | [`postgis`](/ext/e/postgis)  [`postgis_tiger_geocoder`](/ext/e/postgis_tiger_geocoder)  [`address_standardizer`](/ext/e/address_standardizer)  [`pgrouting`](/ext/e/pgrouting)  [`pointcloud`](/ext/e/pointcloud)  [`pg_h3`](/ext/e/h3)  [`q3c`](/ext/e/q3c)  [`ogr_fdw`](/ext/e/ogr_fdw)  [`geoip`](/ext/e/geoip)  [`pg_polyline`](/ext/e/pg_polyline)  [`pg_eviltransform`](/ext/e/pg_eviltransform)  [`pg_geohash`](/ext/e/pg_geohash)  [`pghydro`](/ext/e/pghydro)  [`mobilitydb`](/ext/e/mobilitydb)  [`pg_tzf`](/ext/e/tzf)  [`qdgc`](/ext/e/qdgc) |
| <a class="ext-badge ext-badge--cate rag" href="/ext/cate/rag">RAG</a> | [`pgvector`](/ext/e/vector)  [`vchord`](/ext/e/vchord)  [`pgvectorscale`](/ext/e/vectorscale)  [`pg_vectorize`](/ext/e/vectorize)  [`pg_similarity`](/ext/e/pg_similarity)  [`pg_rrf`](/ext/e/pg_rrf)  [`smlar`](/ext/e/smlar)  [`pg_summarize`](/ext/e/pg_summarize)  [`pg_tiktoken`](/ext/e/pg_tiktoken)  [`pg_tiktoken_c`](/ext/e/pg_tiktoken_c)  [`pg_grammar_guard`](/ext/e/pg_grammar_guard)  [`jev`](/ext/e/jev)  [`pg4ml`](/ext/e/pg4ml)  [`pgml`](/ext/e/pgml)  [`pgmnemo`](/ext/e/pgmnemo)  [`pgcontext`](/ext/e/pgcontext)  [`pg_turbovec`](/ext/e/pg_turbovec)  [`pg_vectorsearch`](/ext/e/pg_vectorsearch) |
| <a class="ext-badge ext-badge--cate fts" href="/ext/cate/fts">FTS</a> | [`pg_search`](/ext/e/pg_search)  [`pgroonga`](/ext/e/pgroonga)  [`pg_bigm`](/ext/e/pg_bigm)  [`vgram`](/ext/e/vgram)  [`zhparser`](/ext/e/zhparser)  [`pg_bestmatch`](/ext/e/pg_bestmatch)  [`vchord_bm25`](/ext/e/vchord_bm25)  [`pg_tokenizer`](/ext/e/pg_tokenizer)  [`pg_biscuit`](/ext/e/biscuit)  [`pg_textsearch`](/ext/e/pg_textsearch)  [`pgx-bm25`](/ext/e/bm25_native)  [`pg_pinyin`](/ext/e/pg_pinyin)  [`pg_kazsearch`](/ext/e/pg_kazsearch)  [`psql_bm25s`](/ext/e/psql_bm25s)  [`pg_fts`](/ext/e/pg_fts)  [`pg_cjk_parser`](/ext/e/pg_cjk_parser)  [`pg_jieba`](/ext/e/pg_jieba)  [`acdat`](/ext/e/acdat)  [`addressing_dictionary`](/ext/e/addressing_dictionary)  [`hunspell`](/ext/e/hunspell_cs_cz)  [`textsearch_intl`](/ext/e/textsearch_intl)  [`pg_icu_parser`](/ext/e/pg_icu_parser)  [`lead`](/ext/e/tin)  [`stannum`](/ext/e/stannum)  [`pg_tre`](/ext/e/pg_tre) |
| <a class="ext-badge ext-badge--cate olap" href="/ext/cate/olap">OLAP</a> | [`citus`](/ext/e/citus)  [`hydra`](/ext/e/columnar)  [`pg_duckdb`](/ext/e/pg_duckdb)  [`pg_mooncake`](/ext/e/pg_mooncake)  [`storage_engine`](/ext/e/storage_engine)  [`pg_clickhouse`](/ext/e/pg_clickhouse)  [`duckdb_fdw`](/ext/e/duckdb_fdw)  [`pg_parquet`](/ext/e/pg_parquet)  [`pg_ducklake`](/ext/e/pg_ducklake)  [`pg_fkpart`](/ext/e/pg_fkpart)  [`pg_partman`](/ext/e/pg_partman)  [`plproxy`](/ext/e/plproxy)  [`pg_strom`](/ext/e/pg_strom)  [`pg_orca`](/ext/e/pg_orca)  [`pg_sorted_heap`](/ext/e/pg_sorted_heap)  [`pg_lake`](/ext/e/pg_lake)  [`pg_table_range`](/ext/e/pg_table_range)  [`pg_improv`](/ext/e/pg_improv) |
| <a class="ext-badge ext-badge--cate feat" href="/ext/cate/feat">FEAT</a> | [`age`](/ext/e/age)  [`pg_liquid`](/ext/e/pg_liquid)  [`one_sparse`](/ext/e/onesparse)  [`pggraph`](/ext/e/graph)  [`pgrdf`](/ext/e/pgrdf)  [`pg_warren`](/ext/e/pg_warren)  [`pgq`](/ext/e/pgq)  [`pgq_node`](/ext/e/pgq_node)  [`pgmq`](/ext/e/pgmq)  [`pgmb`](/ext/e/pgmb)  [`ulak`](/ext/e/ulak)  [`fsm_core`](/ext/e/fsm_core)  [`pg_statecharts`](/ext/e/pg_statecharts)  [`hll`](/ext/e/hll)  [`rum`](/ext/e/rum)  [`pg_lion`](/ext/e/pg_lion)  [`pg_ai_query`](/ext/e/pg_ai_query)  [`pg_ttl_index`](/ext/e/pg_ttl_index)  [`pg_graphql`](/ext/e/pg_graphql)  [`pg_jsonschema`](/ext/e/pg_jsonschema)  [`jsonschema`](/ext/e/jsonschema)  [`is_jsonb_valid`](/ext/e/is_jsonb_valid)  [`jsquery`](/ext/e/jsquery)  [`pg_hint_plan`](/ext/e/pg_hint_plan)  [`hypopg`](/ext/e/hypopg)  [`index_advisor`](/ext/e/index_advisor)  [`pg_plan_filter`](/ext/e/plan_filter)  [`pg_variables`](/ext/e/pg_variables)  [`imgsmlr`](/ext/e/imgsmlr)  [`pg_ivm`](/ext/e/pg_ivm)  [`pg_incremental`](/ext/e/pg_incremental)  [`pg_trickle`](/ext/e/pg_trickle)  [`pg_durable`](/ext/e/pg_durable)  [`pg_disorder`](/ext/e/pg_disorder)  [`pg_local_cache`](/ext/e/pg_local_cache)  [`pg_kv`](/ext/e/pg_kv)  [`provsql`](/ext/e/provsql)  [`orioledb`](/ext/e/orioledb)  [`pg_cardano`](/ext/e/pg_cardano)  [`rdkit`](/ext/e/rdkit)  [`omnigres`](/ext/e/omni)  [`pg_mentat`](/ext/e/pg_mentat) |
| <a class="ext-badge ext-badge--cate lang" href="/ext/cate/lang">LANG</a> | [`pg_tle`](/ext/e/pg_tle)  [`plv8`](/ext/e/plv8)  [`pljs`](/ext/e/pljs)  [`pllua`](/ext/e/pllua)  [`plprql`](/ext/e/plprql)  [`pldebugger`](/ext/e/pldbgapi)  [`plpgsql_check`](/ext/e/plpgsql_check)  [`plprofiler`](/ext/e/plprofiler)  [`plsh`](/ext/e/plsh)  [`pljava`](/ext/e/pljava)  [`plr`](/ext/e/plr)  [`plxslt`](/ext/e/plxslt)  [`pg_mockable`](/ext/e/pg_mockable)  [`pgsqlmock`](/ext/e/pgsqlmock)  [`plx`](/ext/e/plx)  [`pgwasm`](/ext/e/pgwasm)  [`plruby`](/ext/e/plruby)  [`plphp`](/ext/e/plphp)  [`pgtap`](/ext/e/pgtap)  [`faker`](/ext/e/faker)  [`dbt2`](/ext/e/dbt2)  [`pg_regresql`](/ext/e/pg_regresql) |
| <a class="ext-badge ext-badge--cate type" href="/ext/cate/type">TYPE</a> | [`pg_prefix`](/ext/e/prefix)  [`pg_semver`](/ext/e/semver)  [`pg_text_semver`](/ext/e/pg_text_semver)  [`pg_lexo`](/ext/e/pg_lexo)  [`codesystem`](/ext/e/codesystem)  [`pgunit`](/ext/e/unit)  [`pgpdf`](/ext/e/pgpdf)  [`pglite_fusion`](/ext/e/pglite_fusion)  [`md5hash`](/ext/e/md5hash)  [`asn1oid`](/ext/e/asn1oid)  [`pg_roaringbitmap`](/ext/e/roaringbitmap)  [`pgfaceting`](/ext/e/pgfaceting)  [`pgsphere`](/ext/e/pg_sphere)  [`pg_country`](/ext/e/country)  [`pg_xenophile`](/ext/e/pg_xenophile)  [`pg_currency`](/ext/e/currency)  [`iban`](/ext/e/iban)  [`pg_money`](/ext/e/pg_money)  [`pgcollection`](/ext/e/collection)  [`istore`](/ext/e/istore)  [`pgmp`](/ext/e/pgmp)  [`numeral`](/ext/e/numeral)  [`pg_rational`](/ext/e/pg_rational)  [`pguint`](/ext/e/uint)  [`pg_uint128`](/ext/e/uint128)  [`hashtypes`](/ext/e/hashtypes)  [`postbis`](/ext/e/postbis)  [`ip4r`](/ext/e/ip4r)  [`pg_uri`](/ext/e/uri)  [`pg_emailaddr`](/ext/e/emailaddr)  [`postcode`](/ext/e/postcode)  [`pg_acl`](/ext/e/acl)  [`debversion`](/ext/e/debversion)  [`pg_duration`](/ext/e/pg_duration)  [`pg_bikram_sambat`](/ext/e/pg_bikram_sambat)  [`pg_nanotime`](/ext/e/pg_nanotime)  [`pg_rrule`](/ext/e/pg_rrule)  [`pgcalendar`](/ext/e/pgcalendar)  [`timestamp9`](/ext/e/timestamp9)  [`pgbson`](/ext/e/pgbson)  [`chkpass`](/ext/e/chkpass) |
| <a class="ext-badge ext-badge--cate util" href="/ext/cate/util">UTIL</a> | [`pg_gzip`](/ext/e/gzip)  [`pg_bzip`](/ext/e/bzip)  [`pg_zstd`](/ext/e/zstd)  [`pg_http`](/ext/e/http)  [`pg_net`](/ext/e/pg_net)  [`pg_curl`](/ext/e/pg_curl)  [`pg_retry`](/ext/e/pg_retry)  [`pg_fsql`](/ext/e/pg_fsql)  [`pg_protobuf`](/ext/e/pg_protobuf)  [`pgproto`](/ext/e/pgproto)  [`pglock`](/ext/e/pglock)  [`pg_lease`](/ext/e/pg_lease)  [`pgjq`](/ext/e/pgjq)  [`pg_json_diff`](/ext/e/pg_json_diff)  [`pgjwt`](/ext/e/pgjwt)  [`pg_smtp_client`](/ext/e/pg_smtp_client)  [`pg_html5_email_address`](/ext/e/pg_html5_email_address)  [`url_encode`](/ext/e/url_encode)  [`pgsql_tweaks`](/ext/e/pgsql_tweaks)  [`pg_relation_sql`](/ext/e/pg_relation_sql)  [`pg_extra_time`](/ext/e/pg_extra_time)  [`pgpcre`](/ext/e/pgpcre)  [`re2`](/ext/e/re2)  [`icu_ext`](/ext/e/icu_ext)  [`pgqr`](/ext/e/pgqr)  [`pg_envvar`](/ext/e/envvar)  [`pg_byteamagic`](/ext/e/byteamagic)  [`floatfile`](/ext/e/floatfile)  [`external_file`](/ext/e/external_file)  [`pg_render`](/ext/e/pg_render)  [`pg_readme`](/ext/e/pg_readme)  [`ddl_historization`](/ext/e/ddl_historization)  [`data_historization`](/ext/e/data_historization)  [`pg_schedoc`](/ext/e/schedoc)  [`pg_isok`](/ext/e/pg_isok)  [`pg_describe`](/ext/e/pg_describe)  [`colnames`](/ext/e/colnames)  [`pg_hashlib`](/ext/e/hashlib)  [`pg_xxhash`](/ext/e/xxhash)  [`shacrypt`](/ext/e/shacrypt)  [`cryptint`](/ext/e/cryptint)  [`pg_ecdsa`](/ext/e/pguecc)  [`pgsparql`](/ext/e/sparql)  [`pg_opencc`](/ext/e/opencc) |
| <a class="ext-badge ext-badge--cate func" href="/ext/cate/func">FUNC</a> | [`pg_idkit`](/ext/e/pg_idkit)  [`pgx_ulid`](/ext/e/pgx_ulid)  [`pg_uuidv7`](/ext/e/pg_uuidv7)  [`pg_uuid_v8`](/ext/e/pg_uuid_v8)  [`permuteseq`](/ext/e/permuteseq)  [`pg_hashids`](/ext/e/pg_hashids)  [`pg_slug_gen`](/ext/e/pg_slug_gen)  [`sequential_uuids`](/ext/e/sequential_uuids)  [`pg_typeid`](/ext/e/typeid)  [`snowflake`](/ext/e/snowflake)  [`topn`](/ext/e/topn)  [`quantile`](/ext/e/quantile)  [`lower_quantile`](/ext/e/lower_quantile)  [`count_distinct`](/ext/e/count_distinct)  [`omnisketch`](/ext/e/omnisketch)  [`ddsketch`](/ext/e/ddsketch)  [`vasco`](/ext/e/vasco)  [`pgxicor`](/ext/e/xicor)  [`pg_weighted_statistics`](/ext/e/weighted_statistics)  [`pg_statkit`](/ext/e/pg_statkit)  [`datasketches`](/ext/e/datasketches)  [`fbsql`](/ext/e/fbsql)  [`tdigest`](/ext/e/tdigest)  [`hdr_histogram`](/ext/e/hdr_histogram)  [`first_last_agg`](/ext/e/first_last_agg)  [`extra_window_functions`](/ext/e/extra_window_functions)  [`floatvec`](/ext/e/floatvec)  [`aggs_for_vecs`](/ext/e/aggs_for_vecs)  [`aggs_for_arrays`](/ext/e/aggs_for_arrays)  [`argm`](/ext/e/argm)  [`pg_csv`](/ext/e/pg_csv)  [`pg_arraymath`](/ext/e/arraymath)  [`pg_math`](/ext/e/pg_math)  [`pg_random`](/ext/e/random)  [`pg_base36`](/ext/e/base36)  [`pg_base62`](/ext/e/base62)  [`pg_base58`](/ext/e/pg_base58)  [`pg_financial`](/ext/e/financial)  [`pg_accumulator`](/ext/e/pg_accumulator)  [`pg_convert`](/ext/e/convert)  [`pg_try_cast`](/ext/e/pg_try_cast)  [`parray_gin`](/ext/e/parray_gin) |
| <a class="ext-badge ext-badge--cate admin" href="/ext/cate/admin">ADMIN</a> | [`pg_repack`](/ext/e/pg_repack)  [`pg_rewrite`](/ext/e/pg_rewrite)  [`pg_query_rewrite`](/ext/e/pg_query_rewrite)  [`pg_squeeze`](/ext/e/pg_squeeze)  [`pg_dirtyread`](/ext/e/pg_dirtyread)  [`pgfincore`](/ext/e/pgfincore)  [`pg_cooldown`](/ext/e/pg_cooldown)  [`pg_ddlx`](/ext/e/ddlx)  [`pglinter`](/ext/e/pglinter)  [`pg_prioritize`](/ext/e/prioritize)  [`pg_checksums`](/ext/e/pg_checksums)  [`pg_integrity_checksums`](/ext/e/pg_integrity_checksums)  [`pg_readonly`](/ext/e/pg_readonly)  [`pgdd`](/ext/e/pgdd)  [`pg_permissions`](/ext/e/pg_permissions)  [`pgautofailover`](/ext/e/pgautofailover)  [`pg_catcheck`](/ext/e/pg_catcheck)  [`preprepare`](/ext/e/pre_prepare)  [`pg_upless`](/ext/e/pg_upless)  [`pgcozy`](/ext/e/pgcozy)  [`pg_orphaned`](/ext/e/pg_orphaned)  [`pg_crash`](/ext/e/pg_crash)  [`macavity`](/ext/e/macavity)  [`pg_cheat_funcs`](/ext/e/pg_cheat_funcs)  [`pg_fio`](/ext/e/fio)  [`pg_qos`](/ext/e/qos)  [`pg_pathcheck`](/ext/e/pg_pathcheck)  [`pgdisablelogerror`](/ext/e/pgdisablelogerror)  [`online_advisor`](/ext/e/online_advisor)  [`pg_column_tetris`](/ext/e/pg_column_tetris)  [`cat_tools`](/ext/e/cat_tools)  [`pg_living_assertions`](/ext/e/pg_living_assertions)  [`pg_promise_guard`](/ext/e/pg_promise_guard)  [`pg_lock_tree`](/ext/e/pg_lock_tree)  [`pg_savior`](/ext/e/pg_savior)  [`pg_circuit`](/ext/e/pg_circuit)  [`safeupdate`](/ext/e/safeupdate)  [`pg_strict`](/ext/e/pg_strict)  [`pg_drop_events`](/ext/e/pg_drop_events)  [`table_log`](/ext/e/table_log)  [`pgelog`](/ext/e/pgelog)  [`pgagent`](/ext/e/pgagent)  [`pgpool`](/ext/e/pgpool_adm) |
| <a class="ext-badge ext-badge--cate stat" href="/ext/cate/stat">STAT</a> | [`pg_profile`](/ext/e/pg_profile)  [`pg_tracing`](/ext/e/pg_tracing)  [`pg_stat_ch`](/ext/e/pg_stat_ch)  [`pg_stat_backtrace`](/ext/e/pg_stat_backtrace)  [`pg_stat_log`](/ext/e/pg_stat_log)  [`pg_stat_plans`](/ext/e/pg_stat_plans)  [`pg_flight_recorder`](/ext/e/pgfr_record)  [`pgmonitor`](/ext/e/pgmonitor)  [`pgtelemetry`](/ext/e/pgtelemetry)  [`pg_statviz`](/ext/e/pg_statviz)  [`pg_plan_guard`](/ext/e/pg_plan_guard)  [`pg_show_plans`](/ext/e/pg_show_plans)  [`pg_stat_kcache`](/ext/e/pg_stat_kcache)  [`pg_rusage`](/ext/e/pg_rusage)  [`pg_stat_monitor`](/ext/e/pg_stat_monitor)  [`pg_qualstats`](/ext/e/pg_qualstats)  [`pg_store_plans`](/ext/e/pg_store_plans)  [`pg_track_settings`](/ext/e/pg_track_settings)  [`pg_track_optimizer`](/ext/e/pg_track_optimizer)  [`pg_wait_sampling`](/ext/e/pg_wait_sampling)  [`pg_datasentinel`](/ext/e/pg_datasentinel)  [`pgsentinel`](/ext/e/pgsentinel)  [`system_stats`](/ext/e/system_stats)  [`pgexporter_ext`](/ext/e/pgexporter_ext)  [`pg_meta`](/ext/e/meta)  [`pgnodemx`](/ext/e/pgnodemx)  [`pg_statvfs`](/ext/e/pg_statvfs)  [`pg_stat_tcpinfo`](/ext/e/pg_stat_tcpinfo)  [`pg_sqlog`](/ext/e/pg_sqlog)  [`bgw_replstatus`](/ext/e/bgw_replstatus)  [`pgmeminfo`](/ext/e/pgmeminfo)  [`toastinfo`](/ext/e/toastinfo)  [`pg_explain_ui`](/ext/e/explain_ui)  [`pg_relusage`](/ext/e/pg_relusage)  [`pagevis`](/ext/e/pagevis)  [`powa`](/ext/e/powa) |
| <a class="ext-badge ext-badge--cate sec" href="/ext/cate/sec">SEC</a> | [`passwordcheck_cracklib`](/ext/e/passwordcheck_cracklib)  [`supautils`](/ext/e/supautils)  [`aiven_extras`](/ext/e/aiven_extras)  [`pgsodium`](/ext/e/pgsodium)  [`column_encrypt`](/ext/e/column_encrypt)  [`encsearch`](/ext/e/encsearch)  [`passwordpolicy`](/ext/e/passwordpolicy)  [`pg_vault`](/ext/e/supabase_vault)  [`pg_session_jwt`](/ext/e/pg_session_jwt)  [`pg_anon`](/ext/e/anon)  [`pgsmcrypto`](/ext/e/pgsmcrypto)  [`pg_enigma`](/ext/e/pg_enigma)  [`pgaudit`](/ext/e/pgaudit)  [`pgauditlogtofile`](/ext/e/pgauditlogtofile)  [`pg_roast`](/ext/e/pg_roast)  [`pg_auditor`](/ext/e/pg_auditor)  [`logerrors`](/ext/e/logerrors)  [`pg_auth_mon`](/ext/e/pg_auth_mon)  [`pg_jobmon`](/ext/e/pg_jobmon)  [`pg_oidc_validator`](/ext/e/pg_oidc_validator)  [`pg_oidc_validator_rust`](/ext/e/oidc_validator)  [`pgmemento`](/ext/e/pgmemento)  [`credcheck`](/ext/e/credcheck)  [`pgcryptokey`](/ext/e/pgcryptokey)  [`pg_pwhash`](/ext/e/pg_pwhash)  [`login_hook`](/ext/e/login_hook)  [`set_user`](/ext/e/set_user)  [`pg_snakeoil`](/ext/e/pg_snakeoil)  [`pgextwlist`](/ext/e/pgextwlist)  [`pg_command_fw`](/ext/e/pg_command_fw)  [`sslutils`](/ext/e/sslutils)  [`libx509pq`](/ext/e/libx509pq)  [`pg_noset`](/ext/e/noset)  [`block_copy_command`](/ext/e/block_copy_command)  [`pg_policy`](/ext/e/pg_policy)  [`pg_kpart`](/ext/e/pg_kpart)  [`pg_agent_gate`](/ext/e/pg_agent_gate)  [`pg_tde`](/ext/e/pg_tde)  [`pg_vault_tde`](/ext/e/pg_vault_tde) |
| <a class="ext-badge ext-badge--cate fdw" href="/ext/cate/fdw">FDW</a> | [`wrappers`](/ext/e/wrappers)  [`multicorn`](/ext/e/multicorn)  [`odbc_fdw`](/ext/e/odbc_fdw)  [`jdbc_fdw`](/ext/e/jdbc_fdw)  [`pgspider_ext`](/ext/e/pgspider_ext)  [`mysql_fdw`](/ext/e/mysql_fdw)  [`oracle_fdw`](/ext/e/oracle_fdw)  [`tds_fdw`](/ext/e/tds_fdw)  [`db2_fdw`](/ext/e/db2_fdw)  [`sqlite_fdw`](/ext/e/sqlite_fdw)  [`pgbouncer_fdw`](/ext/e/pgbouncer_fdw)  [`etcd_fdw`](/ext/e/etcd_fdw)  [`informix_fdw`](/ext/e/informix_fdw)  [`nominatim_fdw`](/ext/e/nominatim_fdw)  [`mongo_fdw`](/ext/e/mongo_fdw)  [`redis_fdw`](/ext/e/redis_fdw)  [`pg_redis_pubsub`](/ext/e/redis)  [`kafka_fdw`](/ext/e/kafka_fdw)  [`hdfs_fdw`](/ext/e/hdfs_fdw)  [`firebird_fdw`](/ext/e/firebird_fdw)  [`rdf_fdw`](/ext/e/rdf_fdw)  [`oai_fdw`](/ext/e/oai_fdw)  [`aws_s3`](/ext/e/aws_s3)  [`log_fdw`](/ext/e/log_fdw) |
| <a class="ext-badge ext-badge--cate sim" href="/ext/cate/sim">SIM</a> | [`documentdb`](/ext/e/documentdb)  [`pg_projection`](/ext/e/pg_projection)  [`orafce`](/ext/e/orafce)  [`pgtt`](/ext/e/pgtt)  [`session_variable`](/ext/e/session_variable)  [`pg_statement_rollback`](/ext/e/pg_statement_rollback)  [`ivorysql`](/ext/e/ivorysql_ora)  [`db2fce`](/ext/e/db2fce)  [`plpgsql_wrap`](/ext/e/plpgsql_wrap)  [`pg_synonym`](/ext/e/pg_synonym)  [`pg_dbms_metadata`](/ext/e/pg_dbms_metadata)  [`pg_dbms_lock`](/ext/e/pg_dbms_lock)  [`pg_dbms_job`](/ext/e/pg_dbms_job)  [`pg_dbms_errlog`](/ext/e/pg_dbms_errlog)  [`pg_utl_smtp`](/ext/e/pg_utl_smtp)  [`babelfish`](/ext/e/babelfishpg_common)  [`pgmemcache`](/ext/e/pgmemcache)  [`openhalo`](/ext/e/aux_mysql)  [`pgs3`](/ext/e/pgs3)  [`kafgres`](/ext/e/kafgres) |
| <a class="ext-badge ext-badge--cate etl" href="/ext/cate/etl">ETL</a> | [`pglogical`](/ext/e/pglogical)  [`pglogical_ticker`](/ext/e/pglogical_ticker)  [`pgl_ddl_deploy`](/ext/e/pgl_ddl_deploy)  [`logical_ddl`](/ext/e/logical_ddl)  [`pg_failover_slots`](/ext/e/pg_failover_slots)  [`db_migrator`](/ext/e/db_migrator)  [`pgactive`](/ext/e/pgactive)  [`spock`](/ext/e/spock)  [`lolor`](/ext/e/lolor)  [`pgclone`](/ext/e/pgclone)  [`pgmqtt`](/ext/e/pgmqtt)  [`wal2json`](/ext/e/wal2json)  [`wal2mongo`](/ext/e/wal2mongo)  [`decoderbufs`](/ext/e/decoderbufs)  [`decoder_raw`](/ext/e/decoder_raw)  [`mimeo`](/ext/e/mimeo)  [`repmgr`](/ext/e/repmgr)  [`pg_fact_loader`](/ext/e/pg_fact_loader)  [`pg_bulkload`](/ext/e/pg_bulkload) |
{.ext-table .wide .expand}

| <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--license isc" href="/ext/license#isc">ISC</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--license 0bsd" href="/ext/license#0bsd">0BSD</a> | <a class="ext-badge ext-badge--license bsd2clause" href="/ext/license#bsd2clause">BSD-2-Clause</a> | <a class="ext-badge ext-badge--license bsd3clause" href="/ext/license#bsd3clause">BSD-3-Clause</a> | <a class="ext-badge ext-badge--license artistic10" href="/ext/license#artistic10">Artistic-1.0</a> <a class="ext-badge ext-badge--license artistic20" href="/ext/license#artistic20">Artistic-2.0</a> |
|:------:|:------:|:------:|:------:|:------:|:------:|:------:|
{.full-width .wide .expand}

| <a class="ext-badge ext-badge--license apache20" href="/ext/license#apache20">Apache-2.0</a> | <a class="ext-badge ext-badge--license mpl20" href="/ext/license#mpl20">MPL-2.0</a> | <a class="ext-badge ext-badge--license gpl20" href="/ext/license#gpl20">GPL-2.0</a> | <a class="ext-badge ext-badge--license gpl30" href="/ext/license#gpl30">GPL-3.0</a> | <a class="ext-badge ext-badge--license lgpl21" href="/ext/license#lgpl21">LGPL-2.1</a> | <a class="ext-badge ext-badge--license lgpl30" href="/ext/license#lgpl30">LGPL-3.0</a> | <a class="ext-badge ext-badge--license agpl30" href="/ext/license#agpl30">AGPL-3.0</a> | <a class="ext-badge ext-badge--license timescale" href="/ext/license#timescale">Timescale</a> |
|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|
{.full-width .wide .expand}

| <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> | <a class="ext-badge ext-badge--lang cpp" href="/ext/language#cpp">C++</a> | <a class="ext-badge ext-badge--lang rust" href="/ext/language#rust">Rust</a> | <a class="ext-badge ext-badge--lang java" href="/ext/language#java">Java</a> | <a class="ext-badge ext-badge--lang python" href="/ext/language#python">Python</a> | <a class="ext-badge ext-badge--lang sql" href="/ext/language#sql">SQL</a> | <a class="ext-badge ext-badge--lang data" href="/ext/language#data">Data</a> |
|:------:|:------:|:------:|:------:|:------:|:------:|:------:|
{.full-width .wide .expand}



## 兼容系统

8 个系统大版本各有 x86_64 和 aarch64 两种架构，共 16 种平台组合。EL8 保留原生 PG15–18，其余 14 种组合覆盖 PG15–19。465 个独立包族 × 16 种平台 × 5 个 PG 大版本，共有 **37,200 个矩阵位置**，其中包含不适用和缺包的组合。各平台实际可安装的软件包见 [**构建矩阵**](https://pgext.cloud/matrix)。

| **系统** | **版本** | **x86_64** | **aarch64** | **PG版本** |
|:------:|:------:|:----------:|:-----------:|:--------:|
| `RockyLinux 8` | `8` | [`el8.x86_64`](/ext/os/el8.x86_64) | [`el8.aarch64`](/ext/os/el8.aarch64) | {{< pgvers "18,17,16,15" >}} |
| `RockyLinux 9` | `9` | [`el9.x86_64`](/ext/os/el9.x86_64) | [`el9.aarch64`](/ext/os/el9.aarch64) | {{< pgvers "19,18,17,16,15" >}} |
| `RockyLinux 10` | `10` | [`el10.x86_64`](/ext/os/el10.x86_64) | [`el10.aarch64`](/ext/os/el10.aarch64) | {{< pgvers "19,18,17,16,15" >}} |
| `Debian 12` | `12` | [`d12.x86_64`](/ext/os/d12.x86_64) | [`d12.aarch64`](/ext/os/d12.aarch64) | {{< pgvers "19,18,17,16,15" >}} |
| `Debian 13` | `13` | [`d13.x86_64`](/ext/os/d13.x86_64) | [`d13.aarch64`](/ext/os/d13.aarch64) | {{< pgvers "19,18,17,16,15" >}} |
| `Ubuntu 22.04` | `22.04` | [`u22.x86_64`](/ext/os/u22.x86_64) | [`u22.aarch64`](/ext/os/u22.aarch64) | {{< pgvers "19,18,17,16,15" >}} |
| `Ubuntu 24.04` | `24.04` | [`u24.x86_64`](/ext/os/u24.x86_64) | [`u24.aarch64`](/ext/os/u24.aarch64) | {{< pgvers "19,18,17,16,15" >}} |
| `Ubuntu 26.04` | `26.04` | [`u26.x86_64`](/ext/os/u26.x86_64) | [`u26.aarch64`](/ext/os/u26.aarch64) | {{< pgvers "19,18,17,16,15" >}} |
{.ext-table .wide .expand}

> 详见：[操作系统](/ext/os)，[RPM 列表](/ext/rpm)，[DEB 列表](/ext/deb)



--------

## 合作伙伴

Pigsty 向用户提供无可比拟的 PostgreSQL 扩展交付体验，已有多家 PostgreSQL Vendor 使用它进行交付。

- [Pigsty](https://github.com/pgsty/pigsty) — 开箱即用的开源企业级 PostgreSQL RDS 发行版
- [Omnigres](https://docs.omnigres.org/quick_start/) — PostgreSQL as a Platform，在数据库中进行应用开发
- [AutoBase](https://autobase.tech/docs/extensions/install) — 基于 Ansible 的 PG 集群自动化部署，开源 DBaaS
- [TensorChord](https://github.com/tensorchord) — 云原生 AI 基础设施，开发了多个知名 PG 扩展
- [文武IT](https://w3.ww-it.cn/) — 企业级 PostgreSQL 服务商
{.cards}


--------

## 关于项目

本项目由 [**PGSTY**](https://github.com/pgsty) / [**VONNG**](https://vonng.com) 开发维护，并使用 [**Apache 2.0**](https://github.com/pgsty/pig/?tab=Apache-2.0-1-ov-file#readme) 许可证开源。

| **仓库** | **说明** |
|:------|:------|
| [pgsty](https://github.com/pgsty) | PGSTY 组织主页 |
| [pgsty/pgext](https://github.com/pgsty/pgext) | 扩展元数据、用法源稿与管理工具 |
| [pgsty/pigsty](https://github.com/pgsty/pigsty) | PostgreSQL 数据库发行版 |
| [pgsty/pig](https://github.com/pgsty/pig) | PostgreSQL 包管理器 |
| [pgsty/rpm](https://github.com/pgsty/rpm) | RPM 构建源代码 |
| [pgsty/deb](https://github.com/pgsty/deb) | DEB 构建源代码 |
| [pgsty/infra-pkg](https://github.com/pgsty/infra-pkg) | 基础设施包仓库 |
