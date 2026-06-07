---
title: Java基础 | 线程池原理与实践
date: 2024-01-25 14:00:00
categories: 技术文章
tags:
  - Java基础
  - 线程池
  - 并发
---

## 线程池概述

线程池是一种管理线程的机制，通过复用线程减少创建和销毁线程的开销，提高系统性能。

## 线程池核心参数

```java
public ThreadPoolExecutor(
    int corePoolSize,        // 核心线程数
    int maximumPoolSize,     // 最大线程数
    long keepAliveTime,      // 空闲线程存活时间
    TimeUnit unit,           // 时间单位
    BlockingQueue<Runnable> workQueue,  // 任务队列
    ThreadFactory threadFactory,        // 线程工厂
    RejectedExecutionHandler handler    // 拒绝策略
)
```

## 工作流程

1. **提交任务** → 核心线程池未满 → 直接执行
2. **核心线程池满** → 任务队列未满 → 入队等待
3. **队列满** → 未达最大线程数 → 创建新线程执行
4. **达最大线程数** → 执行拒绝策略

## 常见拒绝策略

- `AbortPolicy`：直接抛出异常（默认）
- `CallerRunsPolicy`：由调用者线程执行
- `DiscardPolicy`：丢弃任务
- `DiscardOldestPolicy`：丢弃最老任务