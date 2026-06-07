---
title: Spring Cloud | 服务注册与发现原理
date: 2024-03-10 10:00:00
categories: 技术文章
tags:
  - Spring Cloud
  - Eureka
  - 服务注册
---

## 服务注册与发现概述

在微服务架构中，服务注册与发现是核心组件，负责管理服务实例的生命周期。

## Eureka 原理

### 1. 架构组成

- **Eureka Server**：服务注册中心
- **Eureka Client**：服务提供者和消费者

### 2. 注册流程

1. 服务启动时向 Eureka Server 注册
2. 定期发送心跳（默认 30 秒）
3. 服务下线时注销

### 3. 发现流程

1. 客户端从 Eureka Server 获取服务列表
2. 缓存本地，定期更新
3. 根据负载均衡策略选择实例

## 高可用配置

### 1. Eureka Server 集群

多个 Eureka Server 相互注册，形成集群。

### 2. 自我保护机制

当网络分区时，保留失效服务，避免误删。

## 配置示例

```yaml
server:
  port: 8761

eureka:
  client:
    register-with-eureka: false
    fetch-registry: false
  server:
    enable-self-preservation: true
```