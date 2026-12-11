# 惠多购 · 电商拼团营销系统

Java 后端个人实践项目。用户先查询商品和拼团优惠，再开团或参团。锁单会预占名额，支付达标后成团，退单或超时后释放名额。

**技术栈**　Java 8 · Spring Boot · MyBatis · MySQL · Redis / Redisson · RabbitMQ

## 技术亮点

| 场景 | 实现 |
| --- | --- |
| 优惠试算 | 规则树根据活动、商品和人群标签选择优惠策略，并行读取活动和商品信息。 |
| 拼团锁单 | 责任链校验活动状态、参团限制和剩余名额。Redis 预占名额，异常时回补，同一个外部交易单号可以复用待付款订单。 |
| 成团与回调 | 支付结算在本地事务中更新订单和拼团人数，成团结果通过本地通知任务异步投递。 |
| 退单与超时 | 按订单和拼团状态分流处理，定时扫描超时订单，消费退单消息时通过 Redis 去重再恢复名额。 |

业务入口可从 [MarketIndexController](group-buy-market-trigger/src/main/java/cn/bugstack/trigger/http/MarketIndexController.java) 和 [MarketTradeController](group-buy-market-trigger/src/main/java/cn/bugstack/trigger/http/MarketTradeController.java) 开始。领域规则放在 `group-buy-market-domain`，数据库、Redis 和消息投递实现放在 `group-buy-market-infrastructure`。

## 本地运行

准备 JDK 8、Maven 和 Docker Compose。在 PowerShell 7 中设置本地演示环境的密码，再启动依赖服务并构建应用。

```powershell
$env:MYSQL_ROOT_PASSWORD = Read-Host '本地 MySQL 密码' -MaskInput
$env:RABBITMQ_PASSWORD = Read-Host '本地 RabbitMQ 密码' -MaskInput
$env:REDIS_ADMIN_PASSWORD = Read-Host '本地 Redis 管理界面密码' -MaskInput
docker compose -f docs/dev-ops/docker-compose-environment.yml up -d mysql redis rabbitmq
mvn -DskipTests package
java -jar group-buy-market-app/target/group-buy-market-app.jar
```

应用默认监听 `8091`。本地依赖端口为 MySQL `13306`、Redis `16379`、RabbitMQ `5672`。首次创建 MySQL 容器时会加载示例活动、商品和优惠数据。

## 源码来源

基于小傅哥（Fuzhengwei）的拼团交易营销工程进行个人学习与实践。 [原始项目仓库](https://gitcode.net/KnowledgePlanet/group-buy-market)
