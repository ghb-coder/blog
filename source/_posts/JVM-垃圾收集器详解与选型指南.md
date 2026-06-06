---
title: JVM | 垃圾收集器详解与选型指南
date: 2024-03-10 14:00:00
categories:
  - 软件开发
  - JVM
tags:
  - JVM
  - 垃圾收集器
  - GC
---

## 垃圾收集器概述

垃圾收集器是 JVM 中负责自动内存管理的核心组件，负责回收不再使用的对象所占用的内存。

## 常见垃圾收集器

### 1. Serial 收集器

**特点**：单线程收集，适用于单核 CPU 环境。

```java
// 使用方式
// JVM 参数: -XX:+UseSerialGC
```

**适用场景**：客户端应用、小型服务。

### 2. Parallel 收集器

**特点**：多线程并行收集，注重吞吐量。

```java
// 使用方式
// JVM 参数: -XX:+UseParallelGC
```

**适用场景**：后台运算、批量处理任务。

### 3. CMS 收集器

**特点**：并发收集，注重低延迟。

```java
// 使用方式
// JVM 参数: -XX:+UseConcMarkSweepGC
```

**处理流程**：
1. **初始标记**（Stop The World）
2. **并发标记**
3. **重新标记**（Stop The World）
4. **并发清除**

### 4. G1 收集器

**特点**：分区收集，兼顾吞吐量和延迟。

```java
// 使用方式
// JVM 参数: -XX:+UseG1GC
```

**核心概念**：
- **Region**：将堆划分为多个大小相等的区域
- **Remembered Set**：记录跨 Region 引用
- **Humongous Object**：大对象处理

### 5. ZGC 收集器

**特点**：超低延迟，停顿时间不超过 10ms。

```java
// 使用方式
// JVM 参数: -XX:+UseZGC
```

**适用场景**：大内存、低延迟要求的服务。

## 收集器选型建议

| 场景 | 推荐收集器 |
|------|-----------|
| 小型应用 | Serial |
| 吞吐量优先 | Parallel |
| 低延迟要求 | CMS / G1 |
| 超大内存 | ZGC |

## 调优策略

```java
// 常用 JVM 参数
// 堆内存设置
-Xms4g -Xmx4g

// 新生代设置
-Xmn2g

// 存活区比例
-XX:SurvivorRatio=8

// 开启 G1
-XX:+UseG1GC
-XX:MaxGCPauseMillis=200
```

## 总结

选择合适的垃圾收集器需要综合考虑应用场景、硬件配置和性能要求，通过监控和调优找到最佳方案。