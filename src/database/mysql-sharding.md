---
title: MySQL 分库分表
icon: split
order: 5
category:
  - 数据库
tag:
  - MySQL
  - 分库分表
  - ShardingSphere
  - 分布式ID
description: MySQL 分库分表全攻略，涵盖分片策略、ShardingSphere 实战配置、分布式 ID 方案与数据迁移
---

# MySQL 分库分表

> 单表数据量超过千万、单库 QPS 上万时，读写分离也救不了你。什么时候该分?怎么分?分了之后跨库查询怎么办?这篇文章从决策到落地，系统讲解 MySQL 分库分表。

## 一、什么场景需要分库分表

### 核心指标

::: info 分库分表的触发信号
不是数据量大就该分，而是**单机性能到达瓶颈且无法通过优化解决**时才考虑。
:::

| 指标 | 阈值 | 说明 |
|------|------|------|
| **单表数据量** | > 2000 万行 | B+Tree 层级增加，查询变慢 |
| **单表磁盘** | > 20 GB | 影响缓冲池命中率 |
| **单库 QPS** | > 10000 | CPU / IO 瓶颈，连接数打满 |
| **单库连接数** | 接近上限 | MySQL 默认 max_connections=151 |

### 分库 vs 分表 vs 分库分表

```mermaid
flowchart TB
    A["性能瓶颈"] --> B("瓶颈在哪?")
    B -->|"磁盘 / 单表过大"| C["分表 ✅"]
    B -->|"QPS / 连接数"| D["分库 ✅"]
    B -->|"都到瓶颈"| E["分库分表 ✅"]
    B -->|"只是慢查询"| F["优化索引/SQL ❌"]
    B -->|"读写都高"| G["读写分离优先"]



```

| 方案 | 解决什么 | 不解决什么 | 复杂度 |
|------|---------|-----------|--------|
| **分表** | 单表数据量过大 | 单库 QPS / 连接数 | 中等 |
| **分库** | 单库 QPS / IO / 连接数 | 单表数据量 | 中等 |
| **分库分表** | 两者都解决 | 跨库事务、跨库 JOIN | 高 |
| **读写分离** | 读 QPS 过高 | 写瓶颈 / 数据量 | 低 |

### 什么时候不该分

::: warning 避免过度设计
- 单表 < 1000 万，先优化索引和 SQL
- 没有压测数据支撑，不要为了"未来扩展"提前分
- 可以用归档策略解决的历史数据，不要用分库分表
:::

## 二、分片策略

### 垂直拆分 vs 水平拆分

```mermaid
flowchart LR
    subgraph Vertical["垂直拆分"]
        V1["按业务拆库<br/>user_db / order_db / pay_db"]
        V2["按字段拆表<br/>user_base / user_ext / user_auth"]
    end

    subgraph Horizontal["水平拆分"]
        H1["按分片键拆库<br/>db_0 / db_1 / db_2"]
        H2["按分片键拆表<br/>order_0 / order_1 / order_2"]
    end



```

| 维度 | 垂直拆分 | 水平拆分 |
|------|---------|---------|
| **拆分依据** | 业务模块 / 字段功能 | 分片键的哈希或范围 |
| **解决什么** | 单表字段过多、单库业务耦合 | 单表/单库数据量过大 |
| **复杂度** | 低 | 高 |
| **典型做法** | 微服务化时自然完成 | 需要分片中间件 |

::: tip 拆分顺序建议
**先垂直，后水平**。垂直拆分成本低、风险小，往往能解决大部分问题。垂直拆分后仍有瓶颈，再考虑水平拆分。
:::

### 水平分片的分片键选择

分片键决定了数据分布和查询效率，是最关键的决策。

| 分片键选择 | 优点 | 缺点 | 适用场景 |
|-----------|------|------|----------|
| **user_id** | 分布均匀、查询常见 | 跨用户查询需广播 | 用户中心 |
| **order_id** | 查询精确 | 无法按用户聚合 | 订单详情查询 |
| **tenant_id** | 多租户天然隔离 | 大租户可能倾斜 | SaaS 系统 |
| **created_at** | 时间有序、便于归档 | 热点集中在最新分区 | 日志 / 流水 |

::: warning 分片键原则
1. **高基数**：取值足够多，保证数据均匀分布
2. **高频查询**：80% 的查询都能带分片键
3. **不可变**：分片键一旦确定不能修改
:::

### 分片算法

#### 1. 哈希取模

```java
// 最简单的分片算法
int shardCount = 4;  // 分片数
int shardIndex = userId.hashCode() % shardCount;

// 优化的 MurmurHash(减少碰撞)
int shardIndex = Math.abs(MurmurHash.hash(userId)) % shardCount;
```

| 优点 | 缺点 |
|------|------|
| 数据分布均匀 | 扩容困难(需数据迁移) |
| 实现简单 | 范围查询性能差 |

#### 2. 范围分片

```java
// 按用户 ID 范围分片
// db_0: user_id 1 ~ 1000000
// db_1: user_id 1000001 ~ 2000000
// db_2: user_id 2000001 ~ 3000000
```

| 优点 | 缺点 |
|------|------|
| 范围查询友好 | 数据可能不均匀(热点) |
| 扩容容易(追加新分片) | 新数据集中在新分片 |

#### 3. 一致性哈希

```mermaid
flowchart LR
    A["数据 key"] --> B["哈希环上的位置"]
    C["Node 0"] --> D["顺时针最近的节点"]
    E["Node 1"] --> D
    F["Node 2"] --> D
    B --> D["路由到目标分片"]



```

| 优点 | 缺点 |
|------|------|
| 扩缩容只影响相邻节点 | 实现复杂 |
| 数据迁移量最小 | 需要虚拟节点保证均匀 |

#### 4. 基因分片法(复合分片键)

当查询同时需要两个维度时使用：

```java
// order_id = user_id 的低 4 位 + 自增序列
// 这样既能用 order_id 定位，也能用 user_id 定位
long userId = 123456789L;
long seq = snowflake.nextId();  // 12345
long orderId = (userId % 10000) * 100000000L + seq;
// orderId = 6789 * 100000000 + 12345 = 678900012345

// 从 orderId 反推 shard
int shard = (int)(orderId / 100000000L) % shardCount;
// 从 userId 直接定位
int shard = (int)(userId % shardCount);
```

## 三、ShardingSphere 分库分表实战

### YAML 配置

```yaml
spring:
  shardingsphere:
    datasource:
      names: ds_0,ds_1
      ds_0:
        type: com.zaxxer.hikari.HikariDataSource
        jdbc-url: jdbc:mysql://192.168.1.10:3306/order_db_0
        username: app_user
        password: xxx
      ds_1:
        type: com.zaxxer.hikari.HikariDataSource
        jdbc-url: jdbc:mysql://192.168.1.11:3306/order_db_1
        username: app_user
        password: xxx
    rules:
      sharding:
        tables:
          orders:
            actual-data-nodes: ds_$->{0..1}.orders_$->{0..3}
            database-strategy:
              standard:
                sharding-column: user_id
                sharding-algorithm-name: order_db_mod
            table-strategy:
              standard:
                sharding-column: user_id
                sharding-algorithm-name: order_table_mod
            key-generate-strategy:
              column: order_id
              key-generator-name: snowflake
        sharding-algorithms:
          order_db_mod:
            type: MOD
            props:
              sharding-count: 2
          order_table_mod:
            type: MOD
            props:
              sharding-count: 4
        key-generators:
          snowflake:
            type: SNOWFLAKE
            props:
              worker-id: 1
    props:
      sql-show: true
```

### 分片配置解析

```mermaid
flowchart TB
    A["orders 表"] --> B("分库策略<br/>user_id % 2")
    B -->|0| C["ds_0"]
    B -->|1| D["ds_1"]
    C --> E("分表策略<br/>user_id % 4")
    D --> F("分表策略<br/>user_id % 4")
    E -->|0| G["ds_0.orders_0"]
    E -->|1| H["ds_0.orders_1"]
    E -->|2| I["ds_0.orders_2"]
    E -->|3| J["ds_0.orders_3"]
    F -->|0| K["ds_1.orders_0"]
    F -->|1| L["ds_1.orders_1"]
    F -->|2| M["ds_1.orders_2"]
    F -->|3| N["ds_1.orders_3"]



```

### 常用分片算法配置

```yaml
sharding-algorithms:
  # 哈希取模
  mod_algorithm:
    type: MOD
    props:
      sharding-count: 4

  # 行表达式(简洁写法)
  inline_algorithm:
    type: INLINE
    props:
      algorithm-expression: orders_$->{user_id % 4}

  # 范围分片
  range_algorithm:
    type: RANGE
    props:
      range-lower-bound: 0
      range-upper-bound: 10000000
      sharding-count: 4

  # 复合分片(多列)
  complex_algorithm:
    type: COMPLEX_MOD
    props:
      sharding-count: 4
```

## 四、分布式 ID 方案

分库分表后，自增 ID 不再可用，需要分布式 ID 生成方案。

### 方案对比

| 方案 | 性能 | 可用性 | 趋势性 | 复杂度 | 推荐度 |
|------|------|--------|--------|--------|--------|
| **UUID** | 高 | 高 | ❌ 无序 | 低 | ⭐⭐ |
| **数据库自增** | 低 | 高 | ❌ 单点 | 低 | ⭐ |
| **数据库号段模式** | 高 | 中 | ✅ 趋势递增 | 中 | ⭐⭐⭐ |
| **Snowflake** | 高 | 高 | ✅ 趋势递增 | 中 | ⭐⭐⭐⭐ |
| **Leaf(美团)** | 高 | 高 | ✅ 双 buffer | 中 | ⭐⭐⭐⭐ |
| **Redis INCR** | 中 | 中 | ✅ 递增 | 低 | ⭐⭐ |

### Snowflake 雪花算法

```mermaid
flowchart LR
    A["0"] --> B["41bit 时间戳<br/>(毫秒级,可用 69 年)"]
    B --> C["10bit 机器 ID<br/>(1024 台)"]
    C --> D["12bit 序列号<br/>(每毫秒 4096 个)"]



```

```java
// ShardingSphere 内置雪花算法
// application.yml
spring:
  shardingsphere:
    rules:
      sharding:
        key-generators:
          snowflake:
            type: SNOWFLAKE
            props:
              worker-id: ${WORKER_ID:1}
```

::: warning Snowflake 时钟回拨问题
如果机器时钟回拨(NTP 校时)，可能生成重复 ID。解决方案：
1. 回拨时抛异常，等待时钟追上
2. 使用多 worker-id 轮换
3. 采用美团 Leaf 的 ZooKeeper 方案解决
:::

### 数据库号段模式(Leaf Segment)

```mermaid
sequenceDiagram
    participant App as 应用
    participant Leaf as Leaf Server
    participant DB as 数据库

    App->>Leaf: 获取 ID
    Leaf->>Leaf: 检查本地号段
    Leaf-->>App: 返回 ID(从缓存取)
    Note over Leaf: 缓存号段用完 10% 时
    Leaf->>DB: UPDATE biz_tag SET max_id=max+step
    DB-->>Leaf: 返回新号段
    Note over Leaf: 异步加载,应用无感知



```

```sql
-- Leaf 号段表
CREATE TABLE leaf_alloc (
    biz_tag    VARCHAR(128) NOT NULL COMMENT '业务标识',
    max_id     BIGINT       NOT NULL COMMENT '当前最大 ID',
    step       INT          NOT NULL COMMENT '步长',
    desc       VARCHAR(256)          COMMENT '描述',
    update_time BIGINT               COMMENT '更新时间',
    PRIMARY KEY (biz_tag)
) ENGINE=InnoDB;

INSERT INTO leaf_alloc (biz_tag, max_id, step, update_time)
VALUES ('order', 0, 1000, NOW());
```

## 五、分库分表后的难题

### 跨库 JOIN

分库分表后，JOIN 操作是最棘手的问题。

```mermaid
flowchart TB
    A["需要 JOIN 查询"] --> B("能否避免?")
    B -->|"能"| C["应用层组装 ✅"]
    B -->|"不能"| D("JOIN 的表是否同库?")
    D -->|"是(绑定表)"| E["ShardingSphere 自动处理 ✅"]
    D -->|"否(跨库)"| F["笛卡尔积查询 ❌"]
    F --> G["方案一：全局表<br/>小表广播到每个分片"]
    F --> H["方案二：ER 绑定表<br/>关联表用相同分片键"]
    F --> I["方案三：数据冗余<br/>在主表中冗余关联字段"]
    F --> J["方案四：应用层组装<br/>分别查询后内存 JOIN"]



```

**绑定表配置：**

```yaml
spring:
  shardingsphere:
    rules:
      sharding:
        tables:
          orders:
            actual-data-nodes: ds_$->{0..1}.orders_$->{0..3}
            database-strategy:
              standard:
                sharding-column: user_id
                sharding-algorithm-name: mod_2
          order_items:
            actual-data-nodes: ds_$->{0..1}.order_items_$->{0..3}
            database-strategy:
              standard:
                sharding-column: user_id
                sharding-algorithm-name: mod_2
        # 绑定表：相同 user_id 的 orders 和 order_items 在同一分片
        binding-tables:
          - orders, order_items
```

### 跨库事务

```mermaid
flowchart TB
    A["跨库事务"] --> B("事务类型?")
    B -->|"同一分片内"| C["本地事务 ✅"]
    B -->|"跨分片"| D("一致性要求?")
    D -->|"最终一致即可"| E["柔性事务<br/>消息表 / TCC"]
    D -->|"必须强一致"| F["XA 事务<br/>(性能差,慎用)"]



```

**柔性事务：基于消息表的最终一致性**

```sql
-- 本地消息表
CREATE TABLE local_message (
    id          BIGINT PRIMARY KEY AUTO_INCREMENT,
    biz_id      VARCHAR(64) NOT NULL COMMENT '业务 ID',
    biz_type    VARCHAR(32) NOT NULL COMMENT '业务类型',
    status      TINYINT DEFAULT 0 COMMENT '0:待处理 1:已处理',
    create_time DATETIME DEFAULT CURRENT_TIMESTAMP,
    retry_count INT DEFAULT 0
);
```

```java
@Service
public class OrderService {

    @Transactional
    public void createOrder(Order order) {
        // 1. 本地事务：插入订单 + 消息表
        orderMapper.insert(order);
        localMessageMapper.insert(order.getId(), "DEDUCT_STOCK");
    }
}

// 定时任务：扫描消息表，发送到 MQ
@Scheduled(fixedRate = 5000)
public void scanAndSend() {
    List<LocalMessage> messages = localMessageMapper.selectPending();
    for (LocalMessage msg : messages) {
        try {
            mqTemplate.send("stock.deduct", msg.getBizId());
            localMessageMapper.markProcessed(msg.getId());
        } catch (Exception e) {
            localMessageMapper.incrementRetry(msg.getId());
        }
    }
}
```

### 分布式排序与分页

```mermaid
flowchart TB
    A["分片查询 ORDER BY create_time LIMIT 10"] --> B["每个分片查 TOP 10"]
    B --> C["内存合并排序"]
    C --> D["取全局 TOP 10"]
    Note1["深度翻页问题："] --> E["LIMIT 100000, 10"]
    E --> F["每个分片查 100010 条"]
    F --> G["内存合并后取 10 条"]
    G --> H["❌ 性能极差"]
    H --> I["替代方案："]
    I --> J["游标分页<br/>WHERE id > last_id ORDER BY id"]
    I --> K["ES 搜索<br/>将数据同步到 ES"]



```

::: tip 分页优化建议
- **浅分页**(LIMIT < 1000)：ShardingSphere 自动合并，性能可接受
- **深度翻页**：禁止 `LIMIT offset, size`，改用游标分页 `WHERE id > last_id`
- **搜索场景**：同步到 Elasticsearch，搜索走 ES，详情走 MySQL
:::

## 六、数据迁移

### 停机迁移 vs 平滑迁移

| 方案 | 停机时间 | 风险 | 适用场景 |
|------|---------|------|----------|
| **停机迁移** | 小时级 | 低 | 能接受维护窗口 |
| **双写迁移** | 无 | 中 | 不能停机的在线业务 |
| **Binlog 同步迁移** | 无 | 中 | 大数据量在线迁移 |

### 双写平滑迁移

```mermaid
sequenceDiagram
    participant App as 应用
    participant Old as 旧库(单库)
    participant New as 新库(分库分表)
    participant Sync as 数据同步

    Note over App,Old: 阶段一：双写
    App->>Old: 写入
    App->>New: 写入
    Old->>Sync: Binlog 同步历史数据
    Sync->>New: 补全历史数据

    Note over App,New: 阶段二：数据校验
    App->>Old: 读
    App->>New: 读
    App->>App: 对比数据一致性

    Note over App,New: 阶段三：切读流量
    App->>New: 读(主)
    App->>Old: 读(兜底)

    Note over App,New: 阶段四：切写流量,下线旧库
    App->>New: 写(主)



```

::: warning 迁移注意事项
1. **灰度切换**：先切 10% 流量到新库，观察无问题再全量切换
2. **回滚方案**：保留旧库一段时间，随时可切回
3. **数据校验**：迁移后必须全量校验数据一致性
4. **监控告警**：切换期间加强监控，关注错误率和延迟
:::

## 七、延伸阅读

- [MySQL 核心知识](./mysql.md) — 索引、事务、锁机制、SQL 优化等
- [MySQL 主从复制](./mysql-replication.md) — binlog、GTID、复制延迟与主从切换
- [MySQL 读写分离](./mysql-read-write-splitting.md) — 读写分离架构与 ShardingSphere 配置
- [MySQL 索引深度解析](./mysql-index.md) — B+Tree 原理与索引优化
- [Redis 核心知识](./redis.md) — 缓存架构与 MySQL 配合
- [微服务架构](../architecture/microservice.md) — 分布式数据一致性
