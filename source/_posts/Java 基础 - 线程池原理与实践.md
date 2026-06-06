---
title: Java 基础 - 线程池原理与实践
date: 2024-01-15 10:00:00
categories:
  - 软件开发
  - Java基础
tags:
  - Java基础
  - 线程池
---

## 什么是线程池

线程池是一种基于池化思想管理线程的工具，它将线程统一管理和复用，避免频繁创建和销毁线程带来的性能开销。

## 线程池的优势

1. **降低资源消耗**：通过复用已存在的线程，减少线程创建和销毁的开销
2. **提高响应速度**：任务到达时无需等待线程创建即可立即执行
3. **便于管理**：统一管理线程的创建、销毁和监控

## ThreadPoolExecutor 核心参数

```java
public ThreadPoolExecutor(
    int corePoolSize,        // 核心线程数
    int maximumPoolSize,     // 最大线程数
    long keepAliveTime,      // 空闲线程存活时间
    TimeUnit unit,           // 时间单位
    BlockingQueue<Runnable> workQueue,  // 任务队列
    ThreadFactory threadFactory,         // 线程工厂
    RejectedExecutionHandler handler     // 拒绝策略
)
```

## 常用线程池类型

### FixedThreadPool

固定大小的线程池，核心线程数等于最大线程数：

```java
ExecutorService fixedThreadPool = Executors.newFixedThreadPool(5);
```

### CachedThreadPool

可缓存的线程池，根据需求自动调整线程数量：

```java
ExecutorService cachedThreadPool = Executors.newCachedThreadPool();
```

### SingleThreadExecutor

单线程执行器，保证任务按顺序执行：

```java
ExecutorService singleThreadExecutor = Executors.newSingleThreadExecutor();
```

## 线程池使用建议

1. **合理设置核心参数**：根据业务场景和硬件配置调整线程池大小
2. **选择合适的任务队列**：根据任务特性选择 ArrayBlockingQueue 或 LinkedBlockingQueue
3. **设置拒绝策略**：避免任务过多导致系统崩溃
4. **监控线程池状态**：定期检查线程池运行状态，及时发现问题

## 总结

线程池是 Java 并发编程中非常重要的工具，合理使用线程池可以显著提升系统性能和稳定性。在实际开发中，建议使用 `ThreadPoolExecutor` 而非 `Executors` 工厂方法，以便更好地控制线程池行为。
