---
title: 管理预案
weight: 3250
description: Node 集群管理 SOP：创建，销毁，扩容，缩容，节点故障与磁盘故障的处理。
icon: fa-solid fa-building-columns
modules: [NODE]
categories: [任务]
---

下面是 Node 模块中常用的管理操作：

- [添加节点](#添加节点)
- [移除节点](#移除节点)
- [创建管理员](#创建管理员)
- [绑定VIP](#绑定vip)
- [添加节点监控](#添加节点监控)
- [其他常见任务](#其他常见任务)

更多问题请参考 [FAQ：NODE](/docs/node/faq/)


----------------

## 添加节点

`node_ca` 从管理节点分发 `files/pki/ca/ca.crt`。向现有部署添加节点时，请使用原有 PKI。新环境首次单独执行 `node.yml` 前，按 [分步配置](/docs/setup/config/#加入节点) 准备 CA。

要将节点添加到 Pigsty，您需要对该节点具有无密码的 ssh/sudo 访问权限。

您也可以选择一次性添加一个集群，或使用通配符匹配配置清单中要加入 Pigsty 的节点。

```bash
# ./node.yml -l <cls|ip|group>        # 向 Pigsty 中添加节点的实际剧本
# bin/node-add <selector|ip...>       # 向 Pigsty 中添加节点
bin/node-add node-test                # 初始化节点集群 'node-test'
bin/node-add 10.10.10.10              # 初始化节点 '10.10.10.10'
```

**示例：将 PG 集群 `pg-test` 的三个节点纳入 Pigsty 管理**

{{< asciinema file="demo/node-add.cast" markers="4:执行" speed="1.2" autoplay="true" loop="true" >}}



----------------

## 移除节点

要从 Pigsty 中移除一个节点，您可以使用以下命令：

先确认目标节点上所有业务模块都已按各自流程移除，并检查需要保留的 `vector_data` 缓冲。
确认精确目标后调用脚本：

```bash
# ./node-rm.yml -l <cls|ip|group>    # 从 Pigsty 中移除节点的实际剧本
# bin/node-rm <cls|ip|selector> ...  # 从 pigsty 中移除节点
bin/node-rm node-test                # 移除节点集群 'node-test'
bin/node-rm 10.10.10.10              # 移除节点 '10.10.10.10'
```

您也可以选择一次性移除一个集群，或使用通配符匹配配置清单中要从 Pigsty 移除的节点。

这里的“移除节点”是解除 NODE 纳管：剧本会注销监控/日志/HAProxy 入口，停止 NODE Exporter、Vector、HAProxy 及可选 VIP 服务，并删除 `vector_data`（默认 `/data/vector`）。
它不会卸载软件包、删除管理员用户或 `node_data`，也不会停止 Docker 服务或删除 Docker 数据。详细边界参阅 [`node-rm.yml`](/docs/node/playbook#node-rmyml)。

{{< asciinema file="demo/node-rm.cast" speed="1.2" autoplay="true" loop="true" >}}




----------------

## 创建管理员

如果当前用户没有对节点的无密码 ssh/sudo 访问权限，您可以使用另一个管理员用户来初始化该节点：

```bash
./node.yml -l node-test -t node_admin -k -K -e ansible_user=existing_admin   # 替换为已有管理员的登录名
```


----------------

## 绑定VIP

您可以在节点集群上绑定一个可选的 L2 VIP，使用 [`vip_enabled`](/docs/node/param#vip_enabled) 参数。

```yaml
proxy:
  hosts:
    10.10.10.29: { nodename: proxy-1 }   # 您可以显式指定初始的 VIP 角色：MASTER / BACKUP
    10.10.10.30: { nodename: proxy-2 }   # , vip_role: master }
  vars:
    node_cluster: proxy
    vip_enabled: true
    vip_vrid: 128
    vip_address: 10.10.10.99
    vip_interface: eth1
```

```bash
./node.yml -l proxy -t node_vip     # 首次启用 VIP
./node.yml -l proxy -t vip_refresh  # 刷新 vip 配置（例如指定 master）
```


----------------

## 添加节点监控

如果您想要在现有节点上添加或重新配置监控，可以使用以下命令：

```bash
./node.yml -t node_exporter,node_register  # 配置监控并注册
./node.yml -t vector                        # 配置日志收集
```


----------------

## 其他常见任务

```bash
# Play
./node.yml -t node                            # 完成节点主体初始化（haproxy，监控除外）
./node.yml -t haproxy                         # 在节点上设置 haproxy
./node.yml -t monitor                         # 配置节点监控：node_exporter & vector
./node.yml -t node_vip                        # 为没启用过 VIP 的集群安装、配置、启用 L2 VIP
./node.yml -t vip_config,vip_reload           # 刷新节点 L2 VIP 配置
./node.yml -t haproxy_config,haproxy_reload   # 刷新节点上的服务定义
./node.yml -t node_register                   # 重新将节点注册到 VictoriaMetrics 中
./node.yml -t register_nginx                  # 重新将节点 haproxy 管控界面注册到 Nginx 中

# Task
./node.yml -t node-id        # 生成节点身份标识
./node.yml -t node_name      # 设置主机名，并写入 /etc/sudoers.d/no-fqdn 停用 sudo 的 FQDN 查询
./node.yml -t node_hosts     # 配置节点 /etc/hosts 记录
./node.yml -t node_resolv    # 配置节点 DNS 解析器 /etc/resolv.conf 与 /etc/nsswitch.conf
./node.yml -t node_sec       # 配置安全策略（SELinux 与防火墙）
./node.yml -t node_selinux   # 配置 SELinux 运行模式
./node.yml -t node_firewall  # 配置系统防火墙（firewalld / ufw）
./node.yml -t node_ca        # 配置节点的CA证书
./node.yml -t node_repo      # 配置节点上游软件仓库
./node.yml -t node_pkg       # 在节点上安装操作系统软件包（rpm/deb）
./node.yml -t node_uv        # 配置 uv Python 虚拟环境
./node.yml -t node_feature   # 配置 numa、grub、静态网络等特性
./node.yml -t node_kernel    # 配置操作系统内核模块
./node.yml -t node_tune      # 配置 tuned 调优模板
./node.yml -t node_sysctl    # 设置额外的 sysctl 参数
./node.yml -t node_profile   # 配置节点环境变量：/etc/profile.d/node.sh
./node.yml -t node_alias     # 配置节点命令别名：/etc/profile.d/node.alias.sh
./node.yml -t node_pip       # 配置 /etc/pip.conf（中国区域镜像）
./node.yml -t node_ulimit    # 配置节点资源限制
./node.yml -t node_data      # 配置节点首要数据目录
./node.yml -t node_admin     # 配置管理员用户和ssh密钥
./node.yml -t node_timezone  # 配置节点时区
./node.yml -t node_ntp       # 配置节点 NTP 服务器/客户端
./node.yml -t node_crontab   # 添加/覆盖 crontab 定时任务
./node.yml -t node_vip       # 为节点集群设置可选的 L2 VIP
```


----------------

## 管理 HAProxy 密码

[`haproxy_admin_password`](/docs/node/param#haproxy_admin_password)（默认 `pigsty`）用于 HAProxy 管理界面认证，渲染到 `/etc/haproxy/haproxy.cfg` 中。

修改密码后，使用以下命令刷新配置（热重载，不中断连接）：

```bash
./node.yml -l <目标节点> -t haproxy_config,haproxy_reload
```


----------------

## 防火墙管理

Pigsty 使用 [`node_firewall_mode`](/docs/node/param#node_firewall_mode) 控制防火墙行为。
在 RHEL/Rocky 系统上使用 **firewalld**，在 Debian/Ubuntu 系统上使用 **ufw**。

自 v4.1 起，默认情况下这个参数是 `zone`：Pigsty 会在各发行版上统一启用系统防火墙，并应用“内网信任、公网最小暴露”的规则。
在 `zone` 模式下，内网流量不受防火墙限制，但非内网网段只能访问特定端口。
如果你希望完全自行维护防火墙，请将该参数设置为 `none`（Pigsty 不再管理防火墙状态与规则）。
如果您在云服务器上部署并对互联网开放，这一点尤为重要。

我们建议你只开放必要的端口，例如：22 (SSH), 80/443 (HTTP/HTTPS)，这三个是必要的端口，谨慎对外开放 5432 数据库端口。


### 应用防火墙规则

默认就是 `zone`。如果之前设置过 `none/off`，可以改回 `zone` 以重新启用并应用分区规则：

```yaml
node_firewall_mode: zone              # 启用防火墙并配置区域规则
node_firewall_intranet:               # 信任这些网段（完全放行）
  - 10.0.0.0/8
  - 192.168.0.0/16
  - 172.16.0.0/12
node_firewall_public_port:            # 对公网开放这些端口
  - 22                                # SSH
  - 80                                # HTTP
  - 443                               # HTTPS
```

然后执行：`./node.yml -l <目标> -t node_firewall`

### 开放更多端口

要开放更多端口，将其添加到 `node_firewall_public_port` 并重新执行：

```yaml
node_firewall_public_port: [22, 80, 443, 5432, 6379]  # 添加 PostgreSQL 和 Redis 端口
```

```bash
./node.yml -l <目标> -t node_firewall
```

### 配置内网网段

`node_firewall_intranet` 中的网段会被添加到 **trusted 区域**，拥有完全访问权限：

```yaml
node_firewall_intranet:
  - 10.0.0.0/8           # A 类私网
  - 192.168.0.0/16       # C 类私网
  - 172.16.0.0/12        # B 类私网
  - 100.64.0.0/10        # 运营商级 NAT（如需要）
```

### 删除规则（手动）

> **重要提示**：Pigsty 的防火墙管理是 **只增不删** 的。从配置中移除条目并重新执行
> **不会** 删除已存在的规则。您需要手动删除规则。

```bash {tab="EL (firewalld)" group="el-firewalld-debian-ufw" value="el-firewalld"}
# 从 public 区域删除指定端口
sudo firewall-cmd --zone=public --remove-port=5432/tcp
sudo firewall-cmd --runtime-to-permanent

# 从 trusted 区域删除指定网段
sudo firewall-cmd --zone=trusted --remove-source=10.0.0.0/8
sudo firewall-cmd --runtime-to-permanent

# 查看当前规则
sudo firewall-cmd --zone=public --list-ports
sudo firewall-cmd --zone=trusted --list-sources

# 重置为初始状态（删除所有自定义规则）
sudo firewall-cmd --complete-reload
```

```bash {tab="Debian (ufw)" value="debian-ufw"}
# 删除指定端口规则
sudo ufw delete allow 5432/tcp

# 删除指定网段规则
sudo ufw delete allow from 10.0.0.0/8

# 查看当前规则（带编号）
sudo ufw status numbered

# 按编号删除规则
sudo ufw delete <规则编号>

# 重置为初始状态（删除所有规则，保持 ufw 启用状态）
sudo ufw reset
```

### 关闭防火墙

要完全关闭防火墙，将 `node_firewall_mode` 设置为 `off`：

```yaml
node_firewall_mode: off    # 完全禁用防火墙
```

```bash
./node.yml -l <目标> -t node_firewall
```

或者手动关闭：

```bash {tab="EL (firewalld)" group="el-firewalld-debian-ufw" value="el-firewalld"}
sudo systemctl disable --now firewalld
```

```bash {tab="Debian (ufw)" value="debian-ufw"}
sudo ufw disable
```
