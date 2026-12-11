---
title: COVID-19 数据大盘
weight: 670
date: 2022-01-18
description: 使用 PostgreSQL 和 Grafana 展示世界卫生组织的 COVID-19 疫情数据
module: [APP]
categories: [参考]
---


`pigsty-app` 仓库中的 `covid` 示例使用 PostgreSQL 和 Grafana 展示世界卫生组织的疫情数据。

您可以查阅每个国家与地区 COVID-19 的感染与死亡案例，以及全球的疫情趋势。



-----------

## 概览

GitHub 仓库地址：[https://github.com/Vonng/pigsty-app/tree/master/covid](https://github.com/Vonng/pigsty-app/tree/master/covid)

[**Grafana 仪表盘定义**](https://github.com/Vonng/pigsty-app/blob/master/covid/ui/covid/covid-overview.json)

[![COVID-19 数据分析仪表盘](/img/docs/app/covid.jpg)](https://github.com/Vonng/pigsty-app/blob/master/covid/ui/covid/covid-overview.json)


-----------

## 安装

在管理节点上获取上方示例仓库，进入其中的 `covid/` 目录，再运行 `make`。

```bash
make            # 完成所有配置 
```

其他一些子任务：

```bash
make reload     # download latest data and pour it again
make ui         # install grafana dashboards
make sql        # install database schemas
make download   # download latest data
make load       # load downloaded data into database
make reload     # download latest data and pour it into database
```
