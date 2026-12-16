---
title: "fuzzystrmatch"
linkTitle: "fuzzystrmatch"
description: "确定字符串之间的相似性和距离"
weight: 2380
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://www.postgresql.org/docs/current/fuzzystrmatch.html">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">https://www.postgresql.org/docs/current/fuzzystrmatch.html</div>
    <div class="ext-card__desc">https://www.postgresql.org/docs/current/fuzzystrmatch.html</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`fuzzystrmatch`**](/ext/e/fuzzystrmatch) | `1.2` | <a class="ext-badge ext-badge--cate fts" href="/ext/cate/fts">FTS</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2380  | [**`fuzzystrmatch`**](/ext/e/fuzzystrmatch) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`pg_trgm`](/ext/e/pg_trgm) [`pg_similarity`](/ext/e/pg_similarity) [`smlar`](/ext/e/smlar) [`pgpcre`](/ext/e/pgpcre) [`re2`](/ext/e/re2) [`pg_bigm`](/ext/e/pg_bigm) [`biscuit`](/ext/e/biscuit) [`unaccent`](/ext/e/unaccent) [`citext`](/ext/e/citext) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **下游依赖** | [`postgis_tiger_geocoder`](/ext/e/postgis_tiger_geocoder) |
{.ext-table .ext-table--rel}


## 版本

| **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:------:|:------:|:------:|:------:|:------:|
| <span class="ext-badge ext-badge--avail">1.2</span> | <span class="ext-badge ext-badge--avail">1.2</span> | <span class="ext-badge ext-badge--avail">1.2</span> | <span class="ext-badge ext-badge--avail">1.2</span> | <span class="ext-badge ext-badge--avail">1.2</span> |
{.ext-table .wide .expand}


## 安装

> **提示**：这是 PostgreSQL 内核自带的 contrib 扩展


**创建扩展**：

```sql
CREATE EXTENSION "fuzzystrmatch";
```




## 用法

> [fuzzystrmatch: 判断字符串之间的相似度和距离](https://www.postgresql.org/docs/current/fuzzystrmatch.html)

`fuzzystrmatch` 模块提供了判断字符串之间相似度和距离的函数。

```sql
CREATE EXTENSION fuzzystrmatch;
```

### Soundex

将字符串转换为 Soundex 编码（适用于匹配发音相似的名称）：

```sql
SELECT soundex('Anne'), soundex('Ann'), difference('Anne', 'Ann');
-- A500, A500, 4

SELECT soundex('Anne'), soundex('Andrew'), difference('Anne', 'Andrew');
-- A500, A536, 2

SELECT soundex('Anne'), soundex('Margaret'), difference('Anne', 'Margaret');
-- A500, M626, 0
```

`difference` 函数返回 0-4，其中 4 表示最相似。

### Daitch-Mokotoff Soundex

返回 Daitch-Mokotoff soundex 编码集合（对非英语名称效果更好）：

```sql
SELECT daitch_mokotoff('George');
-- {595000}

SELECT daitch_mokotoff('John');
-- {160000,460000}

-- 查找发音类似 'Schwartzenegger' 的名称
SELECT * FROM s WHERE daitch_mokotoff(nm) && daitch_mokotoff('Schwartzenegger');
```

支持 GIN 索引：

```sql
CREATE INDEX ON s USING gin (daitch_mokotoff(nm) gin__int_ops);
```

### Levenshtein 距离

计算两个字符串之间的编辑距离（插入、删除、替换）：

```sql
SELECT levenshtein('GUMBO', 'GAMBOL');
-- 2

SELECT levenshtein('GUMBO', 'GAMBOL', 2, 1, 1);
-- 3（自定义代价：插入=2，删除=1，替换=1）

-- 有界版本（更快，提前终止）
SELECT levenshtein_less_equal('extensive', 'exhaustive', 2);
-- 3（实际距离超过阈值，返回实际值）

SELECT levenshtein_less_equal('extensive', 'exhaustive', 4);
-- 4
```

### Metaphone

返回字符串的 metaphone 编码：

```sql
SELECT metaphone('GUMBO', 4);
-- KM
```

### Double Metaphone

返回主要和备选编码（处理更多名称变体）：

```sql
SELECT dmetaphone('gumbo');
-- KMP

SELECT dmetaphone_alt('gumbo');
-- KMP
```
