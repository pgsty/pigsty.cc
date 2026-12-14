---
title: Supabase
weight: 2102
date: 2024-06-23
description: 如何使用 Pigsty 自建 Supabase，一键拉起开源 Firebase 替代，后端全栈全家桶。
icon: fas fa-bolt
module: [SOFTWARE]
categories: [概念]
---

> [Supabase](https://supabase.com/) —— Build in a weekend, Scale to millions

Supabase 是一个开源的 Firebase 替代，对 PostgreSQL 进行了封装，并提供了认证，开箱即用的 API，边缘函数，实时订阅，对象存储，向量嵌入能力。
这是一个低代码的一站式后端平台，能让你几乎告别大部分后端开发的工作，只需要懂数据库设计与前端即可快速出活！

Supabase 的口号是：“**花个周末写写，随便扩容至百万**”。诚然，在小微规模（4c8g）内的 Supabase [极有性价比](https://supabase.com/pricing)，堪称赛博菩萨。
—— 但当你真的增长到百万用户时 —— 确实应该认真考虑托管自建 Supabase 了 —— 无论是出于功能，性能，还是成本上的考虑。

Pigsty 为您提供完整的 Supabase 一键自建方案。自建的 Supabase 可以享受完整的 PostgreSQL 监控，IaC，PITR 与高可用，
而且相比 Supabase 云服务，提供了多达 [**{{< param pgext_count >}}**](/ext/list/) 个开箱即用的 PostgreSQL 扩展，并能够更充分地利用现代硬件的性能与成本优势。

完整自建教程，请参考：《[**Supabase自建手册**](/docs/app/supabase)》


![Supabase](/img/pigsty/supabase.webp)

-------

## 快速上手

Pigsty 默认提供的 [`supabase.yml`](https://github.com/pgsty/pigsty/blob/main/conf/supabase.yml) 配置模板定义了一套单节点 Supabase。
当前应用组合跟随 `self-hosted/v0.8.6`（提交 `d65dacd`），默认使用 Envoy 网关和 Pigsty 管理的外置 PostgreSQL 18；模板支持 PG15–19，EL8 最高支持 PG18。完整版本与既有部署升级步骤见 [自建手册](/docs/app/supabase)。

在全新主机上，按 [**标准安装流程**](/docs/setup/install/) 准备 Pigsty，生成清单并检查 [**应用参数**](#配置细节)。

```bash
cd ~/pigsty
./configure -c supabase -g  # 仅用于全新安装
vi pigsty.yml               # 配置域名、外部 URL 和证书
./deploy.yml                # 安装 Pigsty、PostgreSQL 和 Silo
./docker.yml -l supabase  # 在 supabase 组安装 Docker 模块
./app.yml -l supabase     # 在 supabase 组拉起无状态容器
```

中国区域用户注意，请您配置合适的 Docker 镜像站点或代理服务器绕过 GFW 以拉取 DockerHub 镜像。
对于 [专业订阅](/docs/about/service)，我们提供在没有互联网访问的情况下，[离线安装](/docs/setup/offline) Pigsty 与 Supabase 的能力。

Nginx 将 HTTPS 请求转发到同机的 `127.0.0.1:8000`。通过配置的域名（默认 `https://supa.pigsty`）访问 Studio，用户名为 `supabase`，密码取自清单中的 `DASHBOARD_PASSWORD`。

{{< asciinema file="demo/supabase.cast" markers="0:检查环境,11:安装,43:配置,307:Docker,321:域名,340:App,350:检查" speed="1.3" autoplay="true" loop="true" >}}


-------

## 配置细节

`./configure -c supabase -g` 将应用凭据、Vault 根密钥和备份加密密码写入 `~/pigsty/pigsty.yml`。请将清单安全地备份到其他主机。升级时沿用原密钥，不要重新生成。模板默认关闭公开注册。

更完整的配置说明请参阅：《[Supabase自建手册](/docs/app/supabase)》。
