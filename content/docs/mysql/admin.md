---
title: 日常管理
weight: 5013
description: MySQL 集群的状态检查、快捷命令、客户端接入、配置变更、故障自愈，以及成员替换、物理恢复与停机恢复手册。
icon: fa-solid fa-wrench
module: [MYSQL]
categories: [参考]
---

本页覆盖 MYSQL 模块的日常运维操作。总原则：**声明状态改清单，收敛现场跑剧本**——单成员掉线、三节点全员可达的完全停机、以及同 IP 新机替换死机成员等场景，重跑一次 `./mysql.yml -l <集群>` 即可自动收敛自愈；只有物理备份回拷恢复、或不足三台可达的不完整停机场景需要按本页手册人工介入。


--------

## 速查手册

| 操作 | 命令 |
|:---|:---|
| 部署 / 收敛 / 自愈集群 | `./mysql.yml -l <集群>` |
| 预检（不改现场） | `./mysql.yml -l <集群> --check` |
| 本机 root 快捷客户端 | `my`（等价于 `sudo mysql --defaults-extra-file=/etc/mysql/pigsty/root.cnf`） |
| AdminAPI 集群状态（HA） | `mysh`（默认打印 `dba.getCluster().status()`） |
| 查看 MGR 拓扑 | `my -e "SELECT MEMBER_HOST,MEMBER_STATE,MEMBER_ROLE FROM performance_schema.replication_group_members;"` |
| 手工触发备份 | `sudo systemctl start mysql-backup`（HA 上仅可写主库真正执行） |
| 摘除并销毁单个成员 | `./mysql-rm.yml -l <IP> -e mysql_safeguard=false`（目标若为 PRIMARY 会自动先切主） |
| 整集群停服保数据 | `./mysql-rm.yml -l <集群> -e mysql_safeguard=false -e mysql_rm_data=false` |
| 彻底销毁整个集群 | `./mysql-rm.yml -l <集群> -e mysql_safeguard=false`（始终保留备份目录） |
{.full-width}


--------

## 状态检查与快捷命令

节点在安装阶段会自动部署 `/etc/profile.d/mysql.sh`，提供 `my`（全拓扑可用）与 `mysh`（HA 节点可用）两个快捷命令；凭据文件保存在 `/etc/mysql/pigsty/`（仅 root 可读）。示例以 EL 为准：Debian/Ubuntu 上 MySQL 服务单元名为 `mysql` 而非 `mysqld`。

在任意成员上确认服务与拓扑：

```bash
systemctl status mysqld mysqlrouter mysqld_exporter mysql-backup.timer

my -e "
  SELECT MEMBER_HOST, MEMBER_STATE, MEMBER_ROLE, MEMBER_VERSION
  FROM performance_schema.replication_group_members ORDER BY MEMBER_HOST;"
```

健康的三节点集群应显示 3 行 `ONLINE`，其中恰好 1 个 `PRIMARY`。查看 AdminAPI 集群视图可直接使用 `mysh`（或手工调用 `mysqlsh --no-defaults`）：

```bash
mysh

# 等价的手工命令（注意手工运行 mysqlsh 务必携带 --no-defaults）：
sudo mysqlsh --no-defaults --js -e '
shell.options.useWizards=false;
var pw = os.loadTextFile("/etc/mysql/pigsty/cluster-password").replace(/[\r\n]+$/, "");
shell.connect({user:"dbuser_cluster", password:pw, host:"127.0.0.1", port:3306,
  "ssl-mode":"VERIFY_CA", "ssl-ca":"/etc/pki/ca.crt"});
print(dba.getCluster().status());'
```

集群级健康也可以直接看 Grafana [MySQL Overview](https://demo.pigsty.cc/ui/d/mysql-overview)，或查询衍生指标 `mysql:cls:health`（2 健康 / 1 降级 / 0 危险）。


--------

## 客户端接入

HA 集群通过任一成员的 Router 端口（或节点二层 VIP）接入，Router 自动跟随主从切换：

```bash
# 读写入口（当前主库，可填任一成员 IP 或 NODE VIP）
mysql -h <任一成员或VIP> -P 6446 -u app -pDBUser.App --ssl-mode=VERIFY_CA --ssl-ca=/etc/pki/ca.crt app

# 只读入口（从库轮询）
mysql -h <任一成员或VIP> -P 6447 -u app -pDBUser.App --ssl-mode=VERIFY_CA --ssl-ca=/etc/pki/ca.crt app
```

接入建议：

- 服务端强制 TLS，明文连接会被拒绝；普通客户端默认的 `PREFERRED` 模式即可自动协商加密，建议显式 `VERIFY_CA`（JDBC：`sslMode=VERIFY_CA`）并信任 Pigsty CA；
- **二层 VIP 或多地址 DSN**：若在同组启用了 [`NODE`](/docs/node) 模块的二层 VIP（`vip_enabled: true`、`vip_address`、`vip_vrid`），VIP 会在存活节点间漂移并自动写入 TLS 叶证书 SAN，客户端可直接连接 `<vip>:6446`（读写）与 `<vip>:6447`（只读）；若未启用 VIP，建议在应用侧配置 **多地址 DSN**（例如 JDBC `jdbc:mysql://10.10.10.11:6446,10.10.10.12:6446,10.10.10.13:6446/app`）；
- 单机集群没有 Router，直连 `3306`；
- 成员被隔离或失去多数派时，本机 Router 会主动拒绝读写连接（fail-safe），不会提供过期读。

实测参考：主库优雅停机的写中断约 3–4 秒，主库崩溃（`kill -9`）约 20 秒出头（默认驱逐参数），滚动重启期间从库重启对客户端无感。


--------

## 管理数据库与用户

在清单中修改 `mysql_databases` / `mysql_users` 声明，然后收敛：

```bash
./mysql.yml -l my-test                      # 全量收敛（需全员在线）
./mysql.yml -l my-test -t mysql_provision   # 仅执行对象收敛阶段（mysql_db / mysql_user / mysql_platform_user 均是该完整阶段的别名）
```

HA 集群的对象变更只会在当前运行时主库执行并经复制生效。若集群处于单节点故障降级期，`-t mysql_provision` / `-t mysql_db` / `-t mysql_user` 支持通过 `-l` 仅选中存活成员执行（前提是当前 `PRIMARY` 包含在 `-l` 范围内）。声明是增量语义：不会删库、删用户或回收授权；这三类操作请手工执行后同步清单。


--------

## 修改集群参数

参数覆盖统一走 [`mysql_parameters`](/docs/mysql/param#mysql_parameters)：

```yaml
mysql_parameters:
  max_connections: 500
  long_query_time: 2
```

```bash
./mysql.yml -l my-test --check    # 预检：确认将要发生的变更
./mysql.yml -l my-test            # 应用：自动编排滚动重启
```

滚动重启的编排语义（实测验证）：

1. 配置渲染后先做 `mysqld --validate-config` 校验，写错参数当场失败、不动服务；
2. 重启前检查集群健康：**降级集群（少于 3 个 ONLINE）拒绝滚动重启**，先恢复再变更；
3. 从库逐台重启，每台等待回归 `ONLINE` 后再处理下一台；主库最后重启；
4. 主库重启会触发一次自动主从切换，预期数秒写中断；对切换时机敏感的业务请安排变更窗口。

单机集群直接原地重启。


--------

## 主从切换

计划内主从切换（Switchover）可在任一 HA 成员上通过 `mysh` 快捷函数执行：

```bash
mysh 'dba.getCluster().setPrimaryInstance("10.10.10.12:3306")'
```

切换后 Router 自动跟随，无需重新配置。之后可重跑 `./mysql.yml -l <集群>` 确认收敛（运行时主库位置不属于声明状态，剧本不会把主库切回 1 号节点）。


--------

## 成员故障与自愈

**故障中无需人工介入**：主库崩溃后 MGR 约 20 秒内选出新主，Router 自动改道；崩溃成员由 systemd 拉起并自动重新入组。出现滞留异常时按表处理：

| 现象 | 处理 |
|:---|:---|
| 某成员 `MEMBER_STATE` 长期 `OFFLINE`（进程在、GR 停了） | 重跑 `./mysql.yml -l <集群>`，剧本会将其增量 rejoin 回集群 |
| 成员反复无法入组，日志报 `peers not configured` | 同上：收敛会把 `group_replication_group_seeds` 钉回声明值 |
| 网络分区恢复后成员未回归 | 等待约 1 分钟自动重连；仍未回归则重跑 `./mysql.yml -l <集群>` |
| 三台成员全部 `OFFLINE` 但主机均可达 | 直接重跑 `./mysql.yml -l <集群>`，自动选最高 GTID 节点执行 `rebootClusterFromCompleteOutage` |
| 全部 `OFFLINE` 且部分主机损毁失联 | 见 [完全停机恢复](#完全停机恢复) 手工恢复仲裁 |
| 单台机器损坏重装替换 | 用原 IP 装好新机后直接跑 `./node.yml` + `./mysql.yml -l <集群>`，见 [替换故障成员](#替换故障成员) |
{.full-width}

对应告警：`MySQLClusterDegraded`（WARN）、`MySQLClusterDown`（CRIT）、`MySQLDown`（CRIT）。


--------

## 替换故障成员

**机器永久损坏。** 先隔离旧机，确认其他两个成员仍在同一组内且健康。准备同 IP 的新机，保留原来的 `mysql_seq`，使用空数据目录和干净的 Router 状态。失联的旧成员无需运行 `mysql-rm.yml`。在管理节点上执行以下命令。

```bash
./node.yml -l 10.10.10.13
./mysql.yml -l my-test --check
./mysql.yml -l my-test
```

协调脚本通过 AdminAPI 识别新实例，清理旧注册并 Clone 数据。检查三个成员均为 `ONLINE`、只有一个 PRIMARY，验证 Router 读写与只读端口、监控和备份。Clone 耗时取决于数据量与可用带宽。

**计划内重建在线成员。** 确认目标 `ONLINE`，其余成员健康且有可恢复备份。只对要重建的一台执行以下流程。若目标是主库，先自动切主，再正常退组。第二条命令会清除该成员的数据和受管配置，第三条命令从完整集群重新克隆。

```bash
./mysql-rm.yml -l 10.10.10.13 --check -e mysql_safeguard=false
./mysql-rm.yml -l 10.10.10.13 -e mysql_safeguard=false
./mysql.yml -l my-test
```

清单保留三名成员。当前模块支持单机与三成员集群，不能通过删除清单条目改成两节点集群。


--------

## 停服保数据与销毁集群

同一集群只能选择下表中的一种操作。默认的 `mysql_safeguard=true` 阻止移除。先核对清单、备份及维护范围，在选定命令末尾加 `--check` 预检。

| 目的 | 命令 | 本地影响 |
|:---|:---|:---|
| 整组停服 | `./mysql-rm.yml -l my-test -e mysql_safeguard=false -e mysql_rm_data=false` | 注销监控并停服，保留数据与配置 |
| 整组销毁 | `./mysql-rm.yml -l my-test -e mysql_safeguard=false` | 停服、清除数据、受管配置和运行状态 |
| 整组销毁并卸包 | 上一行追加 `-e mysql_rm_pkg=true` | 同时卸载 MySQL 栈软件包 |
{.full-width .wide .expand}

停服保数据后，用 `./mysql.yml -l my-test` 恢复整个集群。单成员摘除要求 `mysql_rm_data=true`。移除剧本始终保留 `mysql_backup_dir`，不再使用 `mysql_rm_confirm` 或退役锁文件。


--------

## 管理备份

```bash
systemctl list-timers mysql-backup.timer          # 查看下次备份时间
sudo systemctl start mysql-backup                 # 手工触发（HA 上仅可写主库真正执行，从库自动跳过）
journalctl -u mysql-backup --since today          # 查看备份日志
```

备份目录布局（在 **当前主库** 的本地磁盘上，默认保留最近 `mysql_backup_retention: 3` 份）：

```text
/data/backups/mysql/<集群名>/
├── 20260729T053900Z/          # 一份已 prepare 的全量备份（可直接恢复）
│   ├── backup.ok              # 提交标记：只有完整成功的备份才有
│   ├── backup.log             # XtraBackup 执行日志
│   └── ...                    # InnoDB 数据文件
├── ...                        # 按 mysql_backup_retention（默认 3）保留最近 N 份
└── latest -> 20260729T053900Z # 原子指向最新一份
```

检查备份新鲜度（HA 集群要在 **所有成员** 上检查，因为备份跟随主库落盘）：

```bash
ansible my-test -b -a 'ls -l /data/backups/mysql/my-test/latest'
```

HA 成员从未当过主库时，本地可能没有 `latest`。核对 `backup.ok` 中的备份编号、`source_uuid` 和 `xtrabackup_checkpoints` 中的 `full-prepared`。单机的来源为 `@@server_uuid`，HA 的来源为 `@@global.group_replication_group_name`。保留份数按主机、按来源独立计算，其他来源与缺少标记的旧备份需单独管理。

成功后更新 `/var/lib/node_exporter/textfile/mysql.prom`。首次失败会记录零时间戳，之后的失败保留最近的成功值。备份或准备阶段的失败日志在 `/var/lib/pigsty/mysql-backup/<UTC 时间戳>.log`。`mysql:cls:backup_time` 取全组最新成功时间，落后 30 小时以上且持续 5 分钟时触发 [`MySQLBackupStale`](/docs/mysql/monitor)。同时核对采集目标和定时器，完全缺失的指标无法触发该表达式。


--------

## 恢复物理备份

> [!WARNING] 回拷会让单机实例回到选定全备的时间点
> 以下示例只适用于同机恢复 `my-meta-1`，实例仍能查询来源，受管配置、凭据和原始身份标记完好。先停止应用写入，确认备份恢复点、凭据、磁盘余量与回退窗口。保留原数据目录和备份副本。HA 故障先按 [替换成员](#替换故障成员) 或 [完全停机恢复](#完全停机恢复) 判断，不能将同一份单机目录覆盖到三名成员。

在 **数据库节点** 上运行下面的 Bash 脚本。按实际情况调整 `svc`（Debian / Ubuntu 为 `mysql`）、数据目录与备份目录。示例要求数据目录是普通目录，挂载点、软链接或缺少身份标记时应先另行制定恢复方案。

```bash
(
  set -euo pipefail
  svc=mysqld
  data=/data/mysql
  base=/data/backups/mysql/my-meta
  old="$data.pre-restore-$(date -u +%Y%m%dT%H%M%SZ)"
  client=(sudo mysql --defaults-extra-file=/etc/mysql/pigsty/root.cnf
          --protocol=socket --socket=/var/run/mysqld/mysqld.sock)
  test "$(sudo realpath -e "$data")" = "$data"
  if mountpoint -q "$data"; then exit 1; fi
  sudo test ! -e "$old"
  sudo test ! -L "$old"
  sudo test -s "$data/.pigsty-mysql-initialized"
  bk=$(sudo realpath -e "$base/latest")
  test "$(dirname "$bk")" = "$base"
  uuid=$("${client[@]}" -NBe 'SELECT @@server_uuid')
  sudo grep -Fxq "source_uuid $uuid" "$bk/backup.ok"
  sudo grep -Fxq "committed full backup $(basename "$bk")" "$bk/backup.ok"
  sudo grep -Eq '^backup_type[[:space:]]*=[[:space:]]*full-prepared$' "$bk/xtrabackup_checkpoints"

  sudo systemctl stop mysql-backup.timer
  test "$(systemctl is-active mysql-backup.service || true)" = inactive
  sudo systemctl stop "$svc"
  test "$(systemctl is-active "$svc" || true)" = inactive
  sudo mv -T "$data" "$old"
  sudo install -d -m 0750 -o mysql -g mysql "$data"
  sudo xtrabackup --no-defaults --copy-back --target-dir="$bk" --datadir="$data"
  sudo rm -f "$data/backup.ok" "$data/backup.log"
  sudo install -d -m 0750 -o mysql -g mysql "$data/binlog" "$data/tmp"
  sudo install -m 0600 -o mysql -g mysql "$old/.pigsty-mysql-initialized" "$data/.pigsty-mysql-initialized"
  sudo chown -R mysql:mysql "$data"
  if command -v restorecon >/dev/null; then sudo restorecon -RF "$data"; fi
  sudo systemctl start "$svc"
  "${client[@]}" -e 'SELECT @@server_uuid, @@gtid_executed; SHOW DATABASES;'
)
```

若检查或启动失败，停止后续操作，保留原目录和恢复现场。不要伪造 `.pigsty-mysql-initialized` 接管未知数据。核对业务表、关键记录和 GTID，确认成功后在 **管理节点** 重新执行完整剧本，恢复定时器并核验备份。

```bash
./mysql.yml -l my-meta
```

回拷后单机可能生成新的 `server_uuid`。若 UUID 改变且备份已启用，`--initial` 会创建一份新基线。核对 `latest/backup.ok` 的来源、备份时间和 `mysql-backup.timer` 状态，确认后再恢复业务写入。


--------

## 完全停机恢复

三个成员全部 `OFFLINE`（如机房断电恢复、或执行过停服保数据）时，分两种情况处理：

### 三台主机全部可达（自动恢复）

只要三台成员的 SSH 与 `mysqld` 均可访问，直接对完整集群运行剧本即可：

```bash
./mysql.yml -l my-test
```

剧本会自动采集三台成员的 `@@gtid_executed` 超集关系，选出事务位点最新的成员以 `force: false` 执行 `dba.rebootClusterFromCompleteOutage("my-test")`，并将残余 `OFFLINE` 成员增量 rejoin 回集群。

### 部分主机损毁失联（手工强制恢复）

若全停的同时有成员硬件损坏无法开机，剧本出于防脑裂安全边界会拒绝自动重建（因为失联机器可能持有更新事务）。确认可接受潜在未同步事务损失后，在存活成员中选出 GTID 最新的一台手工重建：

```bash
# 1. 在所有存活成员上比较已执行 GTID 集合，选出最新的一台（假设为 10.10.10.12）
ansible 10.10.10.11,10.10.10.12 -b -a "mysql --defaults-extra-file=/etc/mysql/pigsty/root.cnf -NBe 'SELECT @@gtid_executed'"

# 2. 在最新成员上用 mysqlsh --no-defaults 重建集群仲裁
sudo mysqlsh --no-defaults --js -e '
shell.options.useWizards=false;
var pw = os.loadTextFile("/etc/mysql/pigsty/cluster-password").replace(/[\r\n]+$/, "");
shell.connect({user:"dbuser_cluster", password:pw, host:"10.10.10.12", port:3306,
  "ssl-mode":"VERIFY_CA", "ssl-ca":"/etc/pki/ca.crt"});
var c = dba.rebootClusterFromCompleteOutage("my-test", {force: true});
print(c.status().defaultReplicaSet.status);'

# 3. 用原 IP 补齐损坏机器后（见「替换故障成员」），整簇运行剧本自动 Clone 补齐三副本
./node.yml  -l 10.10.10.13
./mysql.yml -l my-test
```

要点：

- 重建完成前集群处于 `super_read_only` 无法写入；
- 平台默认 `sql_require_primary_key=ON` 已从源头拦截会阻塞该流程的无主键表。


--------

## 平台密码的边界

三个平台密码的运维边界（详见 [参数参考](/docs/mysql/param#凭据参数)）：

- `mysql_monitor_password`：改清单后重跑即可轮换（Exporter 配置随之更新）；
- `mysql_root_password`：不支持隐式重置。轮换流程：主库手工 `ALTER USER 'root'@'localhost' IDENTIFIED BY '新密码';` → 更新清单 → 重跑收敛凭据文件；
- `mysql_cluster_password`：HA 集群中与 Metadata 和 Router 密钥环绑定，普通重跑拒绝轮换（单机无此限制，改清单重跑即生效）；当前版本没有 HA 自动轮换流程，如必须轮换请通过 AdminAPI 手工操作并同步全部成员的凭据文件后再更新清单。
