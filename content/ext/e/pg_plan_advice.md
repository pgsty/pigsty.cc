---
title: "pg_plan_advice"
linkTitle: "pg_plan_advice"
description: "使用计划建议描述、复现并约束查询执行计划"
weight: 2988
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://www.postgresql.org/docs/19/pgplanadvice.html">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">https://www.postgresql.org/docs/19/pgplanadvice.html</div>
    <div class="ext-card__desc">https://www.postgresql.org/docs/19/pgplanadvice.html</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_plan_advice`**](/ext/e/pg_plan_advice) | `-` | <a class="ext-badge ext-badge--cate feat" href="/ext/cate/feat">FEAT</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2988  | [**`pg_plan_advice`**](/ext/e/pg_plan_advice) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`pg_stash_advice`](/ext/e/pg_stash_advice) [`pg_hint_plan`](/ext/e/pg_hint_plan) [`plan_filter`](/ext/e/plan_filter) [`pg_overexplain`](/ext/e/pg_overexplain) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **下游依赖** | [`pg_stash_advice`](/ext/e/pg_stash_advice) |
{.ext-table .ext-table--rel}


## 版本

| **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:------:|:------:|:------:|:------:|:------:|
| <span class="ext-badge ext-badge--avail">-</span> | <span class="ext-badge ext-badge--miss">✗</span> | <span class="ext-badge ext-badge--miss">✗</span> | <span class="ext-badge ext-badge--miss">✗</span> | <span class="ext-badge ext-badge--miss">✗</span> |
{.ext-table .wide .expand}


## 安装

> **提示**：这是 PostgreSQL 内核自带的 contrib 扩展


请按用法说明显式加载或启用此扩展。具体配置和重启要求见扩展文档。


## 用法

来源：

- [PostgreSQL 19 documentation](https://www.postgresql.org/docs/19/pgplanadvice.html)
- [Module definition](https://github.com/postgres/postgres/blob/REL_19_0/contrib/pg_plan_advice/Makefile)
- [Module implementation](https://github.com/postgres/postgres/blob/REL_19_0/contrib/pg_plan_advice/pg_plan_advice.c)
- [Versioned manual](https://github.com/postgres/postgres/blob/REL_19_0/doc/src/sgml/pgplanadvice.sgml)

`pg_plan_advice` 是 PostgreSQL 19 附带的模块，将规划器选择记录为建议，并据此约束后续规划。本文以 PostgreSQL 19.0 为版本边界，该模块没有独立的 SQL 扩展版本。

### 会话工作流

```sql
LOAD 'pg_plan_advice';
CREATE TEMP TABLE advice_demo (id integer PRIMARY KEY, body text);
EXPLAIN (COSTS OFF, PLAN_ADVICE)
  SELECT * FROM advice_demo d WHERE id = 1;
SET pg_plan_advice.advice = 'SEQ_SCAN(d)';
EXPLAIN (COSTS OFF, PLAN_ADVICE)
  SELECT * FROM advice_demo d WHERE id = 1;
RESET pg_plan_advice.advice;
```

### 启用与反馈

可在拥有足够权限时用 `LOAD` 加载到单个会话，或通过 `session_preload_libraries` 为新会话加载，也可配置 `shared_preload_libraries` 后重启服务器。没有扩展 DDL 步骤。`EXPLAIN (PLAN_ADVICE)` 使用关系别名作为目标生成建议，`pg_plan_advice.advice` 则约束扫描、连接顺序、连接方法或并行方式。

应检查返回的反馈，识别未匹配、冲突、不适用或失败的建议。`pg_plan_advice.feedback_warnings` 可发出警告，`pg_plan_advice.always_store_advice_details` 以额外规划开销保留解释预备语句时有用的细节。

### 限制

建议只能约束核心规划器认为可行的计划，不能强制语义无效的计划，也不能控制聚合策略或集合操作。固定建议可能随数据变化而失效。`pg_stash_advice` 可按查询 ID 保存建议，`pg_plan_guard` 则监控相对认可基线的漂移。
