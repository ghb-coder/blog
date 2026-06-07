---
title: Java并发 | 原子操作与CAS原理
date: 2024-02-01 10:00:00
categories: 技术文章
tags:
  - Java并发
  - Atomic
  - CAS
---

## 原子操作概述

原子操作是指不可被中断的操作，在多线程环境下保证数据一致性。

## CAS 原理

CAS（Compare-And-Swap）是实现原子操作的核心机制：

```java
public final boolean compareAndSet(int expect, int update)
```

### CAS 三要素

1. **内存位置**：要修改的变量
2. **预期值**：期望的当前值
3. **新值**：要设置的值

### 执行流程

1. 读取当前内存值
2. 比较当前值与预期值
3. 相等则更新，否则失败重试

## Atomic 类

JDK 提供了一系列原子类：

- `AtomicInteger`、`AtomicLong`、`AtomicBoolean`
- `AtomicReference`：原子引用
- `AtomicIntegerArray`：原子数组

## ABA 问题

CAS 可能出现 ABA 问题：值从 A 变为 B 再变回 A，CAS 认为未被修改。解决方法：使用 `AtomicStampedReference` 添加版本号。