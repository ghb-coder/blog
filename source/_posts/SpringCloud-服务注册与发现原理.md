---
title: SpringCloud | 服务注册与发现原理
date: 2024-04-01 10:00:00
categories:
  - 软件开发
  - SpringCloud
tags:
  - SpringCloud
  - 服务注册
  - Eureka
---

## 服务注册与发现概述

在微服务架构中，服务注册与发现是核心组件，负责管理服务实例的生命周期和位置信息。

## Eureka 原理

### 1. 核心概念

```java
// Eureka Server - 服务注册中心
// Eureka Client - 服务提供者/消费者

@SpringBootApplication
@EnableEurekaServer
public class EurekaServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(EurekaServerApplication.class, args);
    }
}
```

### 2. 服务注册流程

```java
// 服务提供者注册
@SpringBootApplication
@EnableEurekaClient
public class ProviderApplication {
    public static void main(String[] args) {
        SpringApplication.run(ProviderApplication.class, args);
    }
}
```

**注册流程**：
1. 服务启动时向 Eureka Server 发送注册请求
2. Server 将服务信息存入注册表
3. 定期发送心跳保持活跃状态

### 3. 服务发现流程

```java
// 服务消费者发现服务
@RestController
public class ConsumerController {
    
    @Autowired
    private RestTemplate restTemplate;
    
    @GetMapping("/call")
    public String callService() {
        // 通过服务名调用
        return restTemplate.getForObject(
            "http://service-provider/api/hello", 
            String.class
        );
    }
}
```

## 高可用配置

```yaml
# application.yml
eureka:
  client:
    service-url:
      defaultZone: http://eureka1:8761/eureka/,http://eureka2:8762/eureka/
  server:
    enable-self-preservation: true
```

## 服务剔除机制

```java
// 服务下线检测
// 心跳超时时间: 默认 90 秒
// 自我保护模式: 防止网络抖动导致误删服务
```

## 总结

服务注册与发现是微服务架构的基石，Eureka 提供了简单可靠的实现方案。