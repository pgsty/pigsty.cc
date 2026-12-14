---
title: 指标定义
weight: 5016
description: MySQL 模块的标签模型、衍生指标字典与原始指标族。
icon: fa-solid fa-gauge-high
module: [MYSQL]
categories: [参考]
---

MYSQL 模块的指标来自 `mysqld_exporter`（原始指标，`mysql_` 前缀）、`node_exporter` textfile 备份指标（`/var/lib/node_exporter/textfile/mysql.prom`）与 vmalert 衍生规则（`mysql:ins:*` / `mysql:cls:*`）。Dashboard 与告警优先建立在衍生指标之上，本页是衍生指标的完整字典。


--------

当前 [`files/victoria/rules/mysql.yml`](https://github.com/pgsty/pigsty/blob/main/files/victoria/rules/mysql.yml) 提供 **70 条** 模块记录规则，本页均有列出；另有 `mysql_exporter_up = up{job="mysql"}` 来自 Infra 的 [**共享存活记录规则**](/docs/infra/metric#共享存活记录规则)。这些记录指标不会出现在 `mysqld_exporter` 原始端点中，`mysql_up` 才是 Exporter 对数据库连接的探测结果。

## 公共标签

`mysqld_exporter` 的抓取目标携带 `job=mysql`、`cls`、`ins`、`ip` 和 `topology`（`standalone` 或 `innodb_cluster`）。`mysql:cls:*` 规则按 `cls` 和 `topology` 聚合。备份时间戳来自 `node_exporter`，先按 `ip` 与 MySQL 目标关联。下表中的记录规则名链接到对应的表达式。


--------

## 可用性

| 指标 | 含义 |
|:---|:---|
| [`mysql:ins:exporter_up`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L23) | Exporter 抓取是否成功（传输层健康） |
| [`mysql:ins:up`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L26) | MySQL 连接探测是否成功（数据库健康） |
| [`mysql:ins:uptime`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L29) | 实例运行时长（秒） |
| [`mysql:cls:instances`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L33) | InnoDB Cluster 有抓取目标时按 3 个预期实例计算。其他拓扑统计抓取目标数。 |
| [`mysql:cls:up`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L38) | `mysql_up` 探测成功的实例数，区别于 GR 报告的 ONLINE 成员数。 |
| [`mysql:cls:health`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L228) | 集群健康度：2 健康 / 1 降级可写 / 0 危险 |
{.full-width}

`mysql:cls:health` 对 InnoDB Cluster 要求至少两个成员 ONLINE 且恰好一个 ONLINE 主库。满足条件时，三台都在线得 2，只有两台在线得 1。未满足时为 0。单机取 `2 × mysql:cls:up`。


--------

## 工作负载

| 指标 | 含义 |
|:---|:---|
| [`mysql:ins:qps`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L44) | 最近 1 分钟 `Questions` 的每秒增长量 |
| [`mysql:ins:tps`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L47) | 最近 1 分钟显式 `commit` 和 `rollback` 命令的每秒速率之和 |
| [`mysql:ins:read_qps`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L50) / [`mysql:ins:write_qps`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L53) | 读命令统计 `select` 和 `show.*`，写命令统计 `insert`、`update`、`delete`、`replace` 和 `load`，窗口 1 分钟。 |
| [`mysql:ins:row_ops`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L56) | InnoDB 行操作速率（读/插/改/删分维度） |
| [`mysql:ins:statement_rate`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L61) | 性能模式语句执行速率 |
| [`mysql:ins:statement_latency`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L64) | 语句平均时延（秒） |
| [`mysql:ins:rows_examined_per_query`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L69) | 平均每查询扫描行数 |
| [`mysql:ins:statement_errors`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L135) | 语句错误率 |
| [`mysql:ins:slow_queries`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L88) / [`mysql:ins:slow_query_ratio`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L91) | 慢查询每秒速率（5 分钟）及其与 QPS（1 分钟）的比值。流量突变时注意两个窗口的差异。 |
| [`mysql:ins:no_index_queries`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L138) | 未走索引查询速率 |
{.full-width .wide .expand}


--------

## 连接与会话

| 指标 | 含义 |
|:---|:---|
| [`mysql:ins:connections`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L73) | 当前连接数（Threads_connected） |
| [`mysql:ins:connection_usage`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L76) | 连接数 / `max_connections` 使用率 |
| [`mysql:ins:connection_rate`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L79) | 新建连接速率 |
| [`mysql:ins:threads_running`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L82) / [`mysql:ins:threads_cached`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L85) | 活跃 / 缓存线程数 |
| [`mysql:ins:aborted_connects`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L94) / [`mysql:ins:aborted_clients`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L97) | 失败握手 / 异常断开速率 |
| [`mysql:ins:connection_errors`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L100) | 连接错误总速率 |
| [`mysql:ins:rx_bytes`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L104) / [`mysql:ins:tx_bytes`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L107) | 网络收 / 发字节率 |
{.full-width}


--------

## 临时表、扫描与缓存

| 指标 | 含义 |
|:---|:---|
| [`mysql:ins:tmp_tables`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L111) / [`mysql:ins:tmp_disk_tables`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L114) | 全部内部临时表和落盘临时表的创建速率，窗口 5 分钟。 |
| [`mysql:ins:tmp_disk_ratio`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L117) | 磁盘临时表占比 |
| [`mysql:ins:full_joins`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L120) / [`mysql:ins:full_scans`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L123) | 无索引连接 / 全表扫描速率 |
| [`mysql:ins:sort_merge_passes`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L126) | 排序归并趟数（sort_buffer 不足信号） |
| [`mysql:ins:table_open_cache_hit_ratio`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L129) | 表缓存命中率 |
| [`mysql:ins:open_files_usage`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L132) | 打开文件数使用率 |
{.full-width}


--------

## InnoDB

| 指标 | 含义 |
|:---|:---|
| [`mysql:ins:buffer_pool_hit_ratio`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L142) | 缓冲池命中率 |
| [`mysql:ins:buffer_pool_usage`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L145) / [`mysql:ins:buffer_pool_dirty_ratio`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L148) | 数据字节数占缓冲池容量的比例 / 脏数据字节数占数据字节数的比例 |
| [`mysql:ins:buffer_pool_waits`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L151) | 缓冲池空闲页等待速率（内存压力信号） |
| [`mysql:ins:data_read_bytes`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L154) / [`mysql:ins:data_write_bytes`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L157) | 数据文件读 / 写字节率 |
| [`mysql:ins:data_reads`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L160) / [`mysql:ins:data_writes`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L163) / [`mysql:ins:data_fsyncs`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L166) | 数据文件 IO 与 fsync 速率 |
| [`mysql:ins:redo_bytes`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L170) | Redo 写入字节率 |
| [`mysql:ins:redo_utilization`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L173) | Redo 容量使用率（检查点落后度） |
| [`mysql:ins:log_waits`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L176) | Redo 缓冲等待速率 |
| [`mysql:ins:row_lock_waits`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L179) / [`mysql:ins:row_lock_time`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L182) | 最近 5 分钟每秒行锁等待次数 / 每秒累计等待秒数 |
| [`mysql:ins:deadlocks`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L185) | 死锁速率 |
| [`mysql:ins:history_list_length`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L188) | Purge 滞后（历史链表长度） |
| [`mysql:ins:binlog_bytes`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L191) | Binlog 当前磁盘占用总量（字节） |
{.full-width .wide .expand}


--------

## Group Replication

实例级成员状态（取值为 1 或缺失——不满足条件时序列不存在，告警据此用 `unless` 判断）：

| 指标 | 含义 |
|:---|:---|
| [`mysql:ins:gr_member`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L196) | 本实例处于任意 MGR 成员状态 |
| [`mysql:ins:gr_online`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L202) | 本实例 ONLINE |
| [`mysql:ins:gr_primary`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L205) / [`mysql:ins:gr_secondary`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L208) | 本实例为 ONLINE 主库 / 从库 |
{.full-width}

集群级仲裁与拓扑：

| 指标 | 含义 |
|:---|:---|
| [`mysql:cls:gr_online_members`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L211) | ONLINE 成员数 |
| [`mysql:cls:gr_primary_members`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L216) | ONLINE 主库数 |
| [`mysql:cls:gr_quorum`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L221) | 是否保有多数派（0/1） |
| [`mysql:cls:gr_single_primary`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L224) | 是否恰好单主（0/1） |
{.full-width}

复制管道（认证与应用）：

| 指标 | 含义 |
|:---|:---|
| [`mysql:ins:gr_certifier_queue`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L235) / [`mysql:ins:gr_applier_queue`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L238) | 认证 / 应用队列积压事务数 |
| [`mysql:ins:gr_certifier_queue_ratio`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L252) / [`mysql:ins:gr_applier_queue_ratio`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L255) | 队列积压相对流控阈值的占比 |
| [`mysql:ins:gr_checked_rate`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L244) / [`mysql:ins:gr_applied_rate`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L247) | 事务认证 / 应用速率 |
| [`mysql:ins:gr_conflict_rate`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L241) | 认证冲突速率（多写冲突信号，单主下应为 0） |
{.full-width}


--------

## 备份

由 `mysql-backup` 写入 `/var/lib/node_exporter/textfile/mysql.prom` 后按 `ip` 关联至实例与集群（由于备份跟随当前运行时主库执行，新鲜度在集群维度上判别，例如 `time() - mysql:cls:backup_time`）：

| 指标 | 含义 |
|:---|:---|
| [`mysql:ins:backup_time`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L261) | 本节点最近一次成功本地全量物理备份的 Unix 时间戳（秒） |
| [`mysql:cls:backup_time`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L264) | 集群所有成员中最近一次成功本地全量物理备份的 Unix 时间戳（秒） |
{.full-width}


--------

## 原始指标族

衍生指标未覆盖的细节可直接查询 Exporter 原始指标，常用族：

| 前缀 | 内容 |
|:---|:---|
| `mysql_up` / `up` | 数据库连接探测 / 抓取状态 |
| `mysql_global_status_*` | `SHOW GLOBAL STATUS` 全量计数器 |
| `mysql_global_variables_*` | 关键系统变量（如 `max_connections`） |
| `mysql_perf_schema_events_statements_*` | 语句摘要（按 digest Top 50） |
| `mysql_perf_schema_table_io_waits_*` / `..._index_io_waits_*` | 表 / 索引 IO 等待 |
| `mysql_perf_schema_replication_group_member_info` | MGR 成员状态（`member_state` / `member_role` 维度） |
| `mysql_perf_schema_transactions_*` / `mysql_perf_schema_conflicts_detected_total` | MGR 认证队列、应用队列与冲突统计 |
| `mysql_binlog_*` | Binlog 文件数与尺寸 |
| `mysql_info_schema_processlist_*` | 会话按状态分布 |
| `mysql_backup_last_success_timestamp_seconds` / `mysql_backup_size_bytes` | 本地物理备份最新成功时间戳与字节体积（`node_exporter` textfile） |
{.full-width}

在 VictoriaMetrics 的 vmui（`/select/vmui`）中以 `mysql_` 前缀浏览即可获得完整清单。
