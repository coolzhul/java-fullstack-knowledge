---
title: MySQL 主从复制
icon: replication
order: 3
category:
  - 数据库
tag:
  - MySQL
  - 主从复制
  - binlog
  - GTID
description: 深入讲解 MySQL 主从复制原理，涵盖 binlog 格式、复制流程、GTID、多线程复制与主从切换方案
---

# MySQL 主从复制

> MySQL 主从复制是高可用架构的基石。binlog 怎么选格式?半同步复制 after_sync 和 after_commit 有什么区别?GTID 解决了什么问题?主从切换怎么做?这篇文章从原理到实战，系统讲解 MySQL 主从复制。

## 一、什么场景需要主从复制

::: info 核心动机
主从复制解决的是**数据冗余**和**高可用**问题，不是直接解决性能问题。性能扩展(读多写少)需要配合读写分离才能实现。
:::

### 适合使用

| 场景 | 说明 |
|------|------|
| **高可用容灾** | 主库宕机时快速切换到从库，减少停机时间 |
| **读写分离前置** | 为读写分离提供数据基础，从库承担读流量 |
| **数据备份** | 从库实时同步主库数据，可用于报表查询、数据恢复 |
| **跨机房容灾** | 异地从库作为灾备，机房级故障时切换 |
| **在线 DDL** | 在从库上执行大表变更，验证无误后切换 |

### 不适合使用

| 场景 | 替代方案 |
|------|----------|
| **写性能瓶颈** | 主从复制不提升写能力，考虑分库分表 |
| **强一致要求** | 异步复制有延迟，考虑 Group Replication 或分布式数据库 |
| **单机即可满足** | 过早引入主从增加运维复杂度，先压测确认瓶颈 |
| **数据量极小** | QPS < 2000、数据量 < 50GB 时单机足够 |

```mermaid
flowchart TB
    A["面临数据库问题"] --> B("瓶颈在哪?")
    B -->|"读 QPS 高"| C["读写分离 ✅"<br/>需要主从复制]
    B -->|"写 QPS 高"| D["分库分表"<br/>主从复制无法解决]
    B -->|"需要高可用"| E["主从复制 ✅"<br/>+ 自动切换]
    B -->|"数据量太大"| F["分库分表 / 归档"<br/>主从复制无法解决]
    B -->|"都需要"| G["主从复制 + 读写分离<br/>+ 分库分表"]



```

## 二、复制原理

### binlog 三种格式

binlog 记录所有数据变更操作，是主从复制的核心。MySQL 支持三种格式：

| 格式 | 说明 | 优点 | 缺点 | 适用场景 |
|------|------|------|------|----------|
| **STATEMENT** | 记录 SQL 语句原文 | 日志量小、节省空间 | `NOW()`/`UUID()` 等函数主从结果不一致 | 不推荐生产使用 |
| **ROW** | 记录每行数据的变化 | 数据一致性强，不依赖上下文 | 日志量大(尤其 `UPDATE` 大表) | 默认推荐格式 |
| **MIXED** | 自动选择 STATEMENT 或 ROW | 兼顾日志量与一致性 | 切换逻辑不透明，排查困难 | 一般不推荐 |

```sql
-- 查看与设置 binlog 格式
SHOW VARIABLES LIKE 'binlog_format';
SET GLOBAL binlog_format = 'ROW';
```

::: tip 生产建议
MySQL 5.7 起默认 `binlog_format=ROW`。除非有明确的日志量瓶颈，否则不要改为 STATEMENT 或 MIXED。
:::

### 复制流程详解

MySQL 主从复制的核心流程分为四步：

```mermaid
sequenceDiagram
    participant App as 应用
    participant Master as Master
    participant Dump as Dump Thread
    participant SlaveIO as Slave IO Thread
    participant Relay as Relay Log
    participant SlaveSQL as Slave SQL Thread

    App->>Master: 写操作
    Master->>Master: 写入 binlog 并提交
    Dump->>Master: 读取 binlog 事件
    Dump->>SlaveIO: 发送 binlog 事件
    SlaveIO->>Relay: 写入 Relay Log
    SlaveSQL->>Relay: 读取并重放 SQL
    Note over SlaveSQL: 从库数据与主库一致



```

| 线程 | 位置 | 职责 |
|------|------|------|
| **Binlog Dump Thread** | Master 端 | 读取 binlog 并发送给 Slave |
| **IO Thread** | Slave 端 | 接收 binlog 事件，写入 Relay Log |
| **SQL Thread** | Slave 端 | 读取 Relay Log 并重放 SQL |

### 三种复制模式

```mermaid
flowchart TB
    subgraph Async["异步复制(默认)"]
        A1["Master 写 binlog"] --> A2["立即返回客户端 ✅"]
        A1 --> A3["异步发给 Slave"]
    end

    subgraph SemiSync["半同步复制"]
        B1["Master 写 binlog"] --> B2["发给 Slave"]
        B2 --> B3["Slave 写 Relay Log"]
        B3 --> B4["Slave ACK"]
        B4 --> B5["Master 返回客户端 ✅"]
    end

    subgraph FullSync["全同步复制"]
        C1["Master 写 binlog"] --> C2["发给所有 Slave"]
        C2 --> C3["所有 Slave 重放完成"]
        C3 --> C4["Master 返回客户端 ✅"]
    end



```

| 模式 | 延迟 | 数据一致性 | 可用性 | 配置 |
|------|------|-----------|--------|------|
| **异步复制** | 最低 | 可能丢数据 | 最高 | 默认 |
| **半同步(after_commit)** | 中等 | 极端情况丢数据 | 较高 | `rpl_semi_sync_master_wait_point= AFTER_COMMIT` |
| **半同步(after_sync)** | 中等 | 不丢数据 | 较高 | `rpl_semi_sync_master_wait_point= AFTER_SYNC` |
| **全同步复制** | 最高 | 强一致 | 最低 | MySQL 原生不支持，需 Paxos/Raft |

```sql
-- 安装并开启半同步复制
INSTALL PLUGIN rpl_semi_sync_master SONAME 'semisync_master.so';
INSTALL PLUGIN rpl_semi_sync_slave SONAME 'semisync_slave.so';
SET GLOBAL rpl_semi_sync_master_enabled = ON;
SET GLOBAL rpl_semi_sync_slave_enabled = ON;
SET GLOBAL rpl_semi_sync_master_wait_point = 'AFTER_SYNC';
```

::: warning after_commit vs after_sync
`after_commit`：Master 先提交事务再等 Slave ACK → 如果 ACK 未到但客户端已看到提交，Master 宕机时可能丢数据。`after_sync`：Master 等到 Slave ACK 后再提交事务 → 客户端不会看到未同步的数据，**推荐使用**。
:::

### GTID 复制

**GTID(Global Transaction Identifier)** 是 MySQL 5.6 引入的全局事务标识符，格式为 `source_id:transaction_id`(如 `3E11FA47-71CA-11E1-9E33-C80AA9429562:23`)。

```mermaid
flowchart LR
    A["主库事务提交"] --> B["生成 GTID"]
    B --> C["写入 binlog"]
    C --> D["从库读 Relay Log"]
    D --> E("GTID 已执行?")
    E -->|否| F["执行事务"]
    E -->|是| G["跳过"]
    F --> H["记录到 gtid_executed"]



```

**GTID vs binlog position：**

| 对比项 | binlog position | GTID |
|--------|----------------|------|
| 定位方式 | 文件名 + 偏移量 | 全局唯一 ID |
| 主从切换 | 需手动找位置 | 自动找同步点 |
| 多源复制 | 复杂 | 天然支持 |
| 故障恢复 | 容易出错 | 简单可靠 |
| 跳过事务 | 需手动计算 | `SET GTID_NEXT` 精确跳过 |

```sql
-- 开启 GTID(my.cnf)
-- gtid_mode = ON
-- enforce_gtid_consistency = ON
-- log_slave_updates = ON

-- 查看 GTID 执行情况
SHOW MASTER STATUS\G
-- Executed_Gtid_Set: 3E11FA47-71CA-11E1-9E33-C80AA9429562:1-100

SELECT @@GLOBAL.GTID_EXECUTED;

-- 跳过某个事务(谨慎使用)
SET GTID_NEXT = '3E11FA47-71CA-11E1-9E33-C80AA9429562:42';
BEGIN;
COMMIT;
SET GTID_NEXT = 'AUTOMATIC';
```

### 多线程复制

单线程 SQL Thread 是复制延迟的主要瓶颈，MySQL 不断改进并行复制：

```mermaid
flowchart TB
    subgraph V56["MySQL 5.6 — 库级并行"]
        D1["IO Thread"] --> D2["Coordinator"]
        D2 --> D3["SQL Thread: db1"]
        D2 --> D4["SQL Thread: db2"]
        D2 --> D5["SQL Thread: db3"]
        Note6["同一库内串行"]
    end

    subgraph V57["MySQL 5.7 — 组提交并行"]
        E1["IO Thread"] --> E2["Coordinator"]
        E2 --> E3["SQL Thread: group1"]
        E2 --> E4["SQL Thread: group2"]
        E2 --> E5["SQL Thread: group3"]
        Note7["同组提交事务可并行"]
    end

    subgraph V80["MySQL 8.0 — writeset 并行"]
        F1["IO Thread"] --> F2["Coordinator"]
        F2 --> F3["SQL Thread: ws1"]
        F2 --> F4["SQL Thread: ws2"]
        F2 --> F5["SQL Thread: ws3"]
        Note8["无冲突事务全并行"]
    end



```

```sql
-- MySQL 5.6：库级并行
-- slave_parallel_type = DATABASE, slave_parallel_workers = 4

-- MySQL 5.7+：组提交并行
SET GLOBAL slave_parallel_type = LOGICAL_CLOCK;
SET GLOBAL slave_parallel_workers = 8;
SET GLOBAL binlog_group_commit_sync_delay = 1000;

-- MySQL 8.0：writeset 并行(推荐)
-- binlog_transaction_dependency_tracking = WRITESET, slave_parallel_workers = 16
```

::: tip 并行度选择
`slave_parallel_workers` 建议设置为 CPU 核心数的 1/2 到等值。过高会导致锁竞争，反而降低性能。
:::

## 三、复制延迟

### 延迟原因分析

```mermaid
flowchart LR
    A["复制延迟"] --> B["单线程瓶颈"]
    A --> C["大事务"]
    A --> D["DDL 操作"]
    A --> E["从库硬件差异"]
    A --> F["网络延迟"]
    A --> G["从库负载过高"]
    B --> B1["SQL Thread 串行重放"]
    C --> C1["单条 DELETE 百万行"]
    D --> D1["ALTER TABLE 阻塞"]
    E --> E1["Master SSD / Slave HDD"]
    F --> F1["跨机房 RTT > 5ms"]
    G --> G1["大量读查询挤压 IO"]



```

### 监控延迟

`seconds_behind_master` 基于 SQL Thread 与 IO Thread 时间差计算，IO Thread 延迟时显示为 0(**产生误导**)，且无法感知 Master 未发送的事务。推荐使用 **pt-heartbeat** 替代。

```bash
# 安装
yum install percona-toolkit

# Master 端：每秒写入心跳
pt-heartbeat -h master-host -u monitor -p xxx \
  --create-table --update --interval 1 -D heartbeat

# Slave 端：检测延迟
pt-heartbeat -h slave-host -u monitor -p xxx \
  --monitor --interval 1 -D heartbeat
```

### 解决延迟方案

#### 1. 并行复制

```sql
-- 最直接的方案：开启多线程复制
SET GLOBAL slave_parallel_type = LOGICAL_CLOCK;
SET GLOBAL slave_parallel_workers = 8;
STOP SLAVE;
START SLAVE;
```

#### 2. 拆分大事务

```sql
-- ❌ 错误：一次性删除百万行
DELETE FROM orders WHERE created_at < '2024-01-01';

-- ✅ 正确：分批删除，每批 1000 行
DELETE FROM orders WHERE created_at < '2024-01-01' LIMIT 1000;
-- 循环执行直到影响行数为 0
```

#### 3. 避免长事务和 DDL 锁

```sql
-- DDL 使用 ALGORITHM=INPLACE 减少锁时间
ALTER TABLE orders ADD COLUMN remark VARCHAR(255), ALGORITHM=INPLACE;

-- 大表 DDL 建议用 pt-online-schema-change
pt-online-schema-change \
  h=192.168.1.10,u=admin,p=xxx,D=mydb,t=orders \
  --alter "ADD COLUMN remark VARCHAR(255)" --execute
```

## 四、主从切换方案

### MHA(Master High Availability)

MHA 是最经典的 MySQL 主从切换工具，由 DeNA 开源。

```mermaid
sequenceDiagram
    participant MHA_Mgr as MHA Manager
    participant App as 应用
    participant OldMaster as 旧 Master
    participant S1 as Slave 1
    participant S2 as Slave 2
    participant NewMaster as 新 Master

    MHA_Mgr->>OldMaster: 检测到 Master 故障
    MHA_Mgr->>S1: 对比 Relay Log
    MHA_Mgr->>S2: 对比 Relay Log
    S1->>NewMaster: 补全差异数据
    S2->>NewMaster: 补全差异数据
    NewMaster->>App: 提升为新 Master
    S1-->>NewMaster: 重新指向
    S2-->>NewMaster: 重新指向



```

**MHA 切换流程：** 检测 Master 不可达 → 对比 Slave Relay Log → 补全差异到候选 Master → 提升新 Master → 其余 Slave 重新指向。

```yaml
# mha 配置(/etc/mha/app1.cnf)
[server default]
user=mha_monitor
password=monitor_pass
manager_workdir=/var/log/mha/app1
manager_log=/var/log/mha/app1/manager.log
remote_workdir=/var/log/mha/app1
ssh_user=root
repl_user=repl
repl_password=repl_pass
ping_interval=3
master_ip_failover_script=/usr/local/bin/master_ip_failover

[server1]
hostname=192.168.1.10
candidate_master=1

[server2]
hostname=192.168.1.11

[server3]
hostname=192.168.1.12
```

### Orchestrator

Orchestrator 是 GitHub 开源的高可用管理工具，比 MHA 更现代化。

**核心优势：** 拓扑感知(自动识别主从/级联/环形)、Web UI 可视化、在线 Refactoring、自动故障自愈。

### MySQL InnoDB Cluster(Group Replication)

MySQL 8.0 官方高可用方案，基于 Paxos 协议实现。

```mermaid
flowchart TB
    subgraph GroupReplication["Group Replication(Paxos)"]
        N1["Node 1(Primary,读写)"]
        N2["Node 2(Secondary,只读)"]
        N3["Node 3(Secondary,只读)"]
    end

    subgraph MySQLRouter["MySQL Router"]
        R1["6446 → Primary"]
        R2["6447 → Secondary"]
    end

    App["应用"] --> MySQLRouter
    MySQLRouter --> GroupReplication
    N1 <-->|"Paxos 共识"| N2
    N1 <-->|"Paxos 共识"| N3
    N2 <-->|"Paxos 共识"| N3



```

| 特性 | MHA | Orchestrator | InnoDB Cluster |
|------|-----|-------------|----------------|
| 一致性 | 半同步 | 半同步 | Paxos 强一致 |
| 自动故障转移 | ✅ | ✅ | ✅ |
| 数据零丢失 | 需配合半同步 | 需配合半同步 | ✅(多数派确认) |
| 拓扑管理 | 简单 | 强大 | 内置 |
| 运维复杂度 | 中等 | 中等 | 较低 |
| 最低节点数 | 1 主 + 1 从 | 1 主 + 1 从 | 3 节点 |

### 切换过程中的数据一致性保证

```mermaid
flowchart TB
    A["Master 宕机"] --> B("半同步?")
    B -->|"after_sync"| C["✅ 无数据丢失"]
    B -->|"否 / after_commit"| D["⚠️ 可能丢失未确认事务"]
    D --> E["对比 Relay Log 补全"]
    E --> F["选最新 Slave 为新 Master"]
    F --> G["其余 Slave 重新同步"]
    C --> G



```

::: warning 切换后必做
主从切换后，务必检查所有从库的 `Seconds_Behind_Master`，确认追上后再切回正常流量。
:::

## 五、常见问题与最佳实践

### 主从数据不一致排查与修复

```mermaid
flowchart TB
    A["发现主从不一致"] --> B["pt-table-checksum<br/>计算校验和"]
    B --> C("有差异?")
    C -->|否| D["✅ 一致"]
    C -->|是| E["pt-table-sync<br/>生成修复 SQL"]
    E --> F["在从库执行修复"]
    F --> G["验证结果"]



```

```bash
# 检查一致性(主库执行)
pt-table-checksum h=192.168.1.10,u=checksum,p=xxx \
  --replicate=percona.checksums --databases=mydb

# 查看差异(先 --print 确认再 --execute)
pt-table-sync --print \
  h=192.168.1.10,u=sync,p=xxx h=192.168.1.11,u=sync,p=xxx \
  --replicate=percona.checksums

# 执行修复
pt-table-sync --execute \
  h=192.168.1.10,u=sync,p=xxx h=192.168.1.11,u=sync,p=xxx \
  --replicate=percona.checksums
```

::: warning 修复前备份
执行 `pt-table-sync --execute` 前，务必先 `--print` 检查生成的 SQL，确认无误后再执行。建议先在测试环境验证。
:::

### 主库故障恢复流程

```mermaid
flowchart TB
    A["Master 宕机"] --> B["确认不可恢复"]
    B --> C["MHA/Orchestrator 切换"]
    C --> D["新 Master 上线"]
    D --> E["旧 Master 作为从库追平"]
    E --> F["验证一致,恢复完成"]



```

### 从库只读设置

```sql
-- 普通用户只读
SET GLOBAL read_only = ON;
-- 包括 SUPER 用户也只读(MySQL 5.7.8+)
SET GLOBAL super_read_only = ON;
-- my.cnf 持久化: read_only = ON, super_read_only = ON
```

| 参数 | 作用 | 阻止 SUPER |
|------|------|:---:|
| `read_only` | 阻止普通用户写入 | ❌ |
| `super_read_only` | 阻止所有用户写入 | ✅ |

### 复制过滤的坑

```sql
-- ❌ 危险：replicate-do-db 基于 USE 语句判断
-- 如果跨库操作(USE db1; INSERT INTO db2.t)，会被过滤掉
replicate-do-db = mydb

-- ❌ 同样危险：replicate-ignore-db
replicate-ignore-db = temp_db

-- ✅ 相对安全：基于表名过滤
replicate-do-table = mydb.orders
replicate-wild-do-table = mydb.%   -- 通配符匹配

-- ✅ 最安全：在源端过滤(binlog-do-db / binlog-ignore-db)
-- 但要注意：GTID 复制下源端过滤会导致 GTID 不连续
```

::: warning 复制过滤最佳实践
**不要使用 `replicate-do-db`**，它基于 `USE` 语句判断，跨库 DML 会被意外过滤。推荐使用 `replicate-do-table` 或 `replicate-wild-do-table`。更好的方案是**不在复制层面过滤**，而是在从库权限层面控制。
:::

## 六、延伸阅读

- [MySQL 核心知识](./mysql.md) — 索引、事务、锁机制、SQL 优化等
- [MySQL 索引深度解析](./mysql-index.md) — B+Tree 原理与索引优化
- [读写分离](./mysql-read-write-splitting.md) — 读写分离架构、中间件选型与实战配置
- [分库分表](./mysql-sharding.md) — 分片策略、分布式 ID、跨库方案
- [Redis 核心知识](./redis.md) — 缓存架构与 MySQL 配合
- [微服务架构](../architecture/microservice.md) — 分布式数据一致性
