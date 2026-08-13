---
title: MySQL 读写分离
icon: split
order: 4
category:
  - 数据库
tag:
  - MySQL
  - 读写分离
  - ShardingSphere
description: MySQL 读写分离实战，涵盖架构设计、中间件选型、ShardingSphere 配置与读自己的写解决方案
---

# MySQL 读写分离

> 读写分离是最简单的数据库扩展手段：写走主库、读走从库。但中间件怎么选?路由策略怎么做?复制延迟导致读不到刚写入的数据怎么办?这篇文章从架构到代码，实战讲解 MySQL 读写分离。

## 一、什么场景需要读写分离

::: info 核心前提
读写分离建立在**主从复制**之上，适用于**读多写少**的场景。如果你的写操作本身就是瓶颈，读写分离帮不了你。
:::

### 适合使用

| 场景 | 说明 | 典型比例 |
|------|------|----------|
| **读多写少** | 读 QPS 远大于写 QPS | 读:写 > 5:1 |
| **报表 / BI 查询** | 复杂查询走从库，不影响主库业务 | 慢查询隔离 |
| **读性能扩展** | 单机无法承担读流量，水平扩展从库 | 按需加从库 |
| **热数据 + 历史数据** | 主库存热数据，从库承担历史数据查询 | 按数据冷热分离 |

### 不适合使用

| 场景 | 原因 | 替代方案 |
|------|------|----------|
| **读写均衡** | 主库依然是瓶颈 | 分库分表 / TiDB |
| **写多读少** | 主库压力无法分散 | 分库 / 队列削峰 |
| **强一致性读** | 复制延迟导致读到旧数据 | 强制走主库 / Group Replication |
| **数据量巨大** | 单表数据量 > 5000 万 | 分库分表 |
| **单机足够** | QPS < 5000，读延迟 < 5ms | 先优化索引和 SQL |

```mermaid
flowchart TB
    A["读 QPS 瓶颈"] --> B("读写比?")
    B -->|"读多写少<br/>读:写 > 5:1"| C["✅ 读写分离"]
    B -->|"读写均衡"| D["❌ 分库分表"]
    B -->|"写多读少"| E["❌ 分库 / 消息队列"]
    C --> F("对延迟敏感?")
    F -->|"是"| G["关键读走主库"]
    F -->|"否"| H["全量走从库"]
    G --> I["读写分离 + 主库兜底"]
    H --> I



```

::: tip 何时引入读写分离
先做这两步再决定：
1. **优化单机**：索引、SQL、连接池、缓存，把单机压到极限
2. **压测确认**：证明单机确实扛不住，而不是 SQL 写得烂

过早引入读写分离只会增加复杂度，不解决根本问题。
:::

## 二、架构设计

### 整体架构

读写分离建立在主从复制之上，主库负责写入，一个或多个从库负责读取。

```mermaid
flowchart TB
    App1["应用 1"]
    App2["应用 2"]
    App3["应用 3"]

    subgraph ProxyLayer["代理层(可选)"]
        Proxy["ShardingSphere-Proxy<br/>/ MyCat / MaxScale"]
    end

    subgraph MySQLCluster["MySQL 集群"]
        Master["Master<br/>(读写)"]
        Slave1["Slave 1<br/>(只读)"]
        Slave2["Slave 2<br/>(只读)"]
    end

    App1 --> ProxyLayer
    App2 --> ProxyLayer
    App3 -->|"直连<br/>ShardingSphere-JDBC"| MySQLCluster
    ProxyLayer --> Master
    ProxyLayer --> Slave1
    ProxyLayer --> Slave2



```

### 两种实现方式

```mermaid
flowchart LR
    subgraph ClientSide["客户端嵌入(推荐)"]
        CS1["ShardingSphere-JDBC"] --> CS2["嵌入应用 Jar"]
        CS2 --> CS3["无额外网络跳转"]
    end

    subgraph ProxySide["独立代理"]
        PS1["ShardingSphere-Proxy / MyCat"] --> PS2["独立服务部署"]
        PS2 --> PS3["多一跳网络开销"]
    end



```

| 方式 | 优点 | 缺点 | 适用场景 |
|------|------|------|----------|
| **客户端嵌入** | 性能最优、无额外部署 | 语言绑定、升级需发版 | 单一语言技术栈 |
| **独立代理** | 多语言共享、集中管理 | 多一跳网络、需运维 | 多语言 / 遗留系统 |

## 三、中间件选型

| 特性 | ShardingSphere-JDBC | ShardingSphere-Proxy | MyCat | MaxScale |
|------|--------------------|--------------------|-------|----------|
| **部署方式** | JDBC 驱动(嵌入应用) | 独立代理服务 | 独立代理服务 | 独立代理服务 |
| **语言** | Java | Java | Java | C++ |
| **性能损耗** | 无额外网络跳转 | 多一跳代理 | 多一跳代理 | 多一跳代理 |
| **读写分离** | ✅ | ✅ | ✅ | ✅ |
| **分库分表** | ✅ | ✅ | ✅ | ❌ |
| **运维复杂度** | 低(无需独立部署) | 中等 | 高 | 中等 |
| **社区活跃度** | 高(Apache) | 高 | 低 | 中等 |
| **推荐场景** | Spring Boot 项目首选 | 多语言 / 需集中管理 | 遗留系统 | 纯 MySQL 高可用 |

::: tip 选型建议
新项目优先选择 **ShardingSphere-JDBC**：零额外部署、性能最优、与 Spring Boot 深度集成。如果需要多语言共享同一套分片规则，再考虑 ShardingSphere-Proxy。
:::

## 四、ShardingSphere 读写分离配置

### YAML 配置方式

```yaml
# application.yml
spring:
  shardingsphere:
    datasource:
      names: master,slave0,slave1
      master:
        type: com.zaxxer.hikari.HikariDataSource
        driver-class-name: com.mysql.cj.jdbc.Driver
        jdbc-url: jdbc:mysql://192.168.1.10:3306/mydb?useSSL=false
        username: app_user
        password: xxx
      slave0:
        type: com.zaxxer.hikari.HikariDataSource
        driver-class-name: com.mysql.cj.jdbc.Driver
        jdbc-url: jdbc:mysql://192.168.1.11:3306/mydb?useSSL=false&readOnly=true
        username: app_user
        password: xxx
      slave1:
        type: com.zaxxer.hikari.HikariDataSource
        driver-class-name: com.mysql.cj.jdbc.Driver
        jdbc-url: jdbc:mysql://192.168.1.12:3306/mydb?useSSL=false&readOnly=true
        username: app_user
        password: xxx
    rules:
      readwrite-splitting:
        data-sources:
          rw:
            write-data-source-name: master
            read-data-source-names: slave0,slave1
            load-balancer-name: round-robin
        load-balancers:
          round-robin:
            type: ROUND_ROBIN
    props:
      sql-show: true
```

### Java 配置方式

```java
@Configuration
public class ReadWriteSplitConfig {

    @Bean
    public DataSource dataSource() {
        HikariDataSource master = createDS("jdbc:mysql://192.168.1.10:3306/mydb");
        HikariDataSource slave0 = createDS("jdbc:mysql://192.168.1.11:3306/mydb");
        HikariDataSource slave1 = createDS("jdbc:mysql://192.168.1.12:3306/mydb");

        ReadwriteSplittingRuleConfiguration rule = new ReadwriteSplittingRuleConfiguration(
            Collections.singletonMap("rw", new ReadwriteSplittingDataSourceRuleConfiguration(
                "rw", "master", Arrays.asList("slave0", "slave1"), "round-robin")),
            Collections.singletonMap("round-robin",
                new LoadBalancerAlgorithmConfiguration("ROUND_ROBIN", Collections.emptyMap())));

        Map<String, DataSource> dsMap = new HashMap<>();
        dsMap.put("master", master);
        dsMap.put("slave0", slave0);
        dsMap.put("slave1", slave1);
        return ShardingSphereDataSourceFactory.createDataSource(
            dsMap, Collections.singleton(rule), new Properties());
    }

    private HikariDataSource createDS(String url) {
        HikariDataSource ds = new HikariDataSource();
        ds.setJdbcUrl(url);
        ds.setUsername("app_user");
        ds.setPassword("xxx");
        return ds;
    }
}
```

### 从库负载均衡策略

```yaml
# ShardingSphere 支持三种负载均衡策略
load-balancers:
  round-robin:
    type: ROUND_ROBIN          # 轮询(默认)
  random:
    type: RANDOM               # 随机
  weight:
    type: WEIGHT                # 权重
    props:
      slave0: 1                 # 从库 0 权重
      slave1: 2                 # 从库 1 权重(分配更多读流量)
```

## 五、路由策略

### 路由决策流程

```mermaid
flowchart TB
    A["SQL 请求"] --> B("路由判断")
    B -->|"INSERT/UPDATE/DELETE"| C["→ Master"]
    B -->|"SELECT"| D("进一步判断")
    D -->|"事务内"| C
    D -->|"强制主库 Hint"| C
    D -->|"普通查询"| E["→ Slave(轮询/随机/权重)"]



```

### 1. 基于注解路由

通过自定义注解 + AOP 实现细粒度的读写分离控制。

```java
// 自定义注解
@Target({ElementType.METHOD, ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
public @interface Master {}

@Target({ElementType.METHOD, ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
public @interface Slave {}
```

```java
// AOP 切面
@Aspect
@Component
public class ReadWriteSplitAspect {

    @Before("@annotation(master)")
    public void setMaster(Master master) {
        DynamicDataSource.setMaster();
    }

    @Before("@annotation(slave)")
    public void setSlave(Slave slave) {
        DynamicDataSource.setSlave();
    }

    @After("@annotation(master) || @annotation(slave)")
    public void clear() {
        DynamicDataSource.clear();
    }
}
```

```java
// 使用示例
@Service
public class OrderService {

    @Master  // 强制走主库
    public Order getOrderForUpdate(Long orderId) {
        return orderMapper.selectForUpdate(orderId);
    }

    @Slave   // 强制走从库
    public Order getOrder(Long orderId) {
        return orderMapper.selectById(orderId);
    }
}
```

### 2. 基于事务自动路由

Spring 事务内自动走主库，保证事务一致性。

```java
@Service
public class UserService {

    @Transactional
    public void createUser(User user) {
        userMapper.insert(user);
        logMapper.insertLog("CREATE_USER", user.getId());
        // 事务内的 SELECT 也走主库，保证读到刚写入的数据
        User created = userMapper.selectById(user.getId());
    }
}
```

::: tip 事务内读
事务内的所有 SQL(包括 SELECT)都会走主库，这是由 Spring 事务管理器在事务开启时绑定的，无需额外配置。
:::

### 3. 基于 Hint 强制路由

ShardingSphere 提供 HintManager，可在代码中强制指定路由。

```java
@Service
public class ProductService {

    public Product getFromMaster(Long productId) {
        HintManager hintManager = HintManager.getInstance();
        hintManager.setWriteRouteOnly();
        try {
            return productMapper.selectById(productId);
        } finally {
            hintManager.close();
        }
    }
}
```

### 手写动态数据源

如果不用 ShardingSphere，可以基于 Spring 的 `AbstractRoutingDataSource` 手写：

```java
public class DynamicDataSource extends AbstractRoutingDataSource {

    private static final ThreadLocal<String> DATASOURCE_KEY = new ThreadLocal<>();
    private static final ThreadLocal<Boolean> JUST_WROTE = new ThreadLocal<>();

    public static void setMaster() {
        DATASOURCE_KEY.set("master");
        JUST_WROTE.set(true);
    }

    public static void setSlave() {
        if (Boolean.TRUE.equals(JUST_WROTE.get())) {
            DATASOURCE_KEY.set("master");
            return;
        }
        DATASOURCE_KEY.set("slave");
    }

    public static void clear() {
        DATASOURCE_KEY.remove();
        JUST_WROTE.remove();
    }

    @Override
    protected Object determineCurrentLookupKey() {
        return DATASOURCE_KEY.get();
    }
}
```

## 六、读自己的写问题

写入主库后立即从从库读取，可能因复制延迟读不到刚写入的数据。

```mermaid
sequenceDiagram
    participant Client
    participant Master
    participant Slave

    Client->>Master: 1. INSERT order(id=100)
    Master-->>Client: 2. 写入成功 ✅
    Client->>Slave: 3. SELECT WHERE id=100
    Slave-->>Client: 4. ❌ 返回空(复制延迟)



```

### 三种解决方案

| 方案 | 原理 | 优点 | 缺点 |
|------|------|------|------|
| **Sticky Session** | 写后一段时间内绑定主库 | 实现简单 | 增加主库压力 |
| **强制走主库** | 关键读操作始终走主库 | 100% 一致 | 无法利用从库 |
| **版本号校验** | 写入时记录版本，读取时比对 | 可感知延迟 | 需要业务配合 |

### 方案一：Sticky Session

```java
// 写操作后标记，后续 N 秒内强制走主库
public class DynamicDataSource extends AbstractRoutingDataSource {

    private static final ThreadLocal<Long> MASTER_UNTIL = new ThreadLocal<>();

    public static void markMasterFor(int seconds) {
        MASTER_UNTIL.set(System.currentTimeMillis() + seconds * 1000L);
    }

    public static void clear() {
        MASTER_UNTIL.remove();
    }

    @Override
    protected Object determineCurrentLookupKey() {
        Long until = MASTER_UNTIL.get();
        if (until != null && System.currentTimeMillis() < until) {
            return "master";
        }
        return "slave";
    }
}
```

### 方案二：强制走主库

关键业务场景(如支付后查询订单状态)直接走主库，参见上方 Hint 路由和注解路由。

### 方案三：版本号校验

```java
@Service
public class OrderService {

    @Autowired
    private RedisTemplate<String, Long> redisTemplate;

    public void createOrder(Order order) {
        orderMapper.insert(order);
        // 写入 Redis 标记(TTL > 最大延迟时间)
        String key = "order:read_master:" + order.getUserId();
        redisTemplate.opsForValue().set(key, 1L, 2, TimeUnit.SECONDS);
    }

    public Order getLatestOrder(Long userId) {
        String key = "order:read_master:" + userId;
        if (Boolean.TRUE.equals(redisTemplate.hasKey(key))) {
            HintManager hintManager = HintManager.getInstance();
            hintManager.setWriteRouteOnly();
            try {
                return orderMapper.selectLatestByUserId(userId);
            } finally {
                hintManager.close();
            }
        }
        return orderMapper.selectLatestByUserId(userId);
    }
}
```

::: tip 方案选择建议
- 对一致性要求不高(如普通列表页)：默认走从库即可
- 对一致性要求高但频率低(如支付后查订单)：**强制走主库**
- 需要平衡性能与一致性(如用户个人页)：**Sticky Session**
- 需要精确控制(如订单详情页)：**版本号校验**
:::

## 七、延伸阅读

- [MySQL 核心知识](./mysql.md) — 索引、事务、锁机制、SQL 优化等
- [MySQL 主从复制](./mysql-replication.md) — binlog、GTID、复制延迟与主从切换
- [MySQL 索引深度解析](./mysql-index.md) — B+Tree 原理与索引优化
- [分库分表](./mysql-sharding.md) — 分片策略、分布式 ID、跨库方案
- [Redis 核心知识](./redis.md) — 缓存架构与 MySQL 配合
- [微服务架构](../architecture/microservice.md) — 分布式数据一致性
