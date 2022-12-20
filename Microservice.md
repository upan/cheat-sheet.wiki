## 微服务体系
目前的微服务体系主流以SpringCloud为主，目前又分为三个流派SpringCloudNetflex 、SpringCloudAlibba以及近期开源的[Spring-Cloud-Tencent](https://github.com/Tencent/spring-cloud-tencent)
其他的还有dubbo和grpc、brpc等 。

### Spring Cloud
[Spring Cloud](https://spring.io/projects/spring-cloud),是一系列框架的集合，其基于Spring Boot的开发便利性巧妙地简化了分布式系统基础设施的开发，构建了服务治理(发现注册)、配置中心、消息总线、负载均衡、断路器、数据监控、分布式会话和集群状态管理等功能，为我们提供一整套企业级分布式云应用的完美解决方案。
Spring Cloud 具有特性，以及适用于哪些场景等包含：
- Distributed/versioned configuration，基于版本的分布式配置管理
- Service registration and discovery，服务注册与发现
- Routing,路由
- Service-to-service calls,服务之间调用（依赖）
- Load balancing,负载均衡
- Circuit Breakers,断路器
- Global locks,全局锁（分布式锁）
- Leadership election and cluster state,选主以及集群状态管理
- Distributed messaging,分布式消息服务
### Spring Cloud Netflex

### Spring cloud Alibaba

### Spring Cloud Tencent
Spring Cloud Tencent 是腾讯开源的一站式微服务解决方案。Spring Cloud Tencent 实现了 Spring Cloud 标准微服务 SPI，开发者可以基于 Spring Cloud Tencent 快速开发 Spring Cloud 微服务架构应用。Spring Cloud Tencent 的核心依托腾讯开源的一站式服务发现与治理平台  Polarismesh ，实现各种分布式微服务场景。
Spring Cloud Tencent提供的能力包括但不限于：
![Spring Cloud Tencent 能力模型](https://user-images.githubusercontent.com/4991116/170412323-ecaf544c-1d7b-45db-9cf0-591544e50c64.png)



## 服务注册与发现
TODO

## 负载均衡
TODO
## 服务动态配置
TODO

## HTTP调用框架

## 服务网关
TODO

## 分布式缓存
TODO

## 服务治理：限流、熔断、降级
TODO
### 限流
TODO
### 熔断&降级
TODO
## 分布式事务
解决方案有几种：使用RocketMQ的事务消息
## 分布式ID
TODO
## 分库分表
目前使用最多的解决方案是 sharding-jdbc

## 消息队列
TODO

## 可观测性：服务监控和链路追踪
TODO

## Mock 框架
TODO
## 数据同步
TODO
## 日志体系
TODO：ELK
## DevOPS
TODO
## 其他
TODO
云原生，后面单独开一页进行梳理
