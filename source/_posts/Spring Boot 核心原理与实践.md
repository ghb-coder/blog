---
title: Spring Boot | 核心原理与实践
date: 2024-03-01 10:00:00
categories: 技术文章
tags:
  - Spring Boot
  - 自动配置
  - 启动流程
---

## Spring Boot 概述

Spring Boot 简化了 Spring 应用的开发，通过自动配置快速构建应用。

## 核心特性

### 1. 自动配置

根据 classpath 中的依赖自动配置 Bean：

```java
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

### 2. 起步依赖

通过一个依赖引入相关技术栈：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

### 3. 命令行界面

支持通过命令行参数配置应用。

## 启动流程

1. **创建 SpringApplication**
2. **运行 run() 方法**
3. **加载应用上下文**
4. **执行自动配置**
5. **启动内嵌服务器**

## 自动配置原理

1. `@EnableAutoConfiguration` 注解启用自动配置
2. Spring Boot 扫描 `META-INF/spring.factories`
3. 根据条件注解判断是否生效