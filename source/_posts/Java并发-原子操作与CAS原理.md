---
title: Java并发 | 原子操作与CAS原理
date: 2024-03-15 16:00:00
categories:
  - 软件开发
  - Java并发
tags:
  - Java并发
  - CAS
  - Atomic
---

## 原子操作概述

原子操作是指不可中断的操作，要么全部执行成功，要么全部不执行。在并发编程中，原子操作是保证线程安全的基础。

## CAS 原理

### 1. 什么是 CAS

CAS（Compare-And-Swap）是一种乐观锁机制，通过硬件指令实现原子操作。

```java
// CAS 操作的三个参数
// 1. 内存位置 (V)
// 2. 预期原值 (A)
// 3. 新值 (B)

// 操作逻辑
if (V == A) {
    V = B;
    return true;
} else {
    return false;
}
```

### 2. Java 中的 CAS 实现

```java
import java.util.concurrent.atomic.AtomicInteger;

public class CasExample {
    private static AtomicInteger counter = new AtomicInteger(0);
    
    public static void increment() {
        // CAS 操作
        int expect;
        int update;
        do {
            expect = counter.get();
            update = expect + 1;
        } while (!counter.compareAndSet(expect, update));
    }
}
```

### 3. ABA 问题

**问题描述**：当一个值从 A 变为 B，再变回 A 时，CAS 会认为值没有变化。

**解决方案**：

```java
import java.util.concurrent.atomic.AtomicStampedReference;

// 使用版本号解决 ABA 问题
AtomicStampedReference<String> ref = 
    new AtomicStampedReference<>("A", 1);

// 更新时同时检查版本号
int stamp = ref.getStamp();
boolean success = ref.compareAndSet("A", "B", stamp, stamp + 1);
```

## 原子类应用

### 1. 基本类型原子类

```java
AtomicInteger
AtomicLong  
AtomicBoolean
```

### 2. 数组类型原子类

```java
AtomicIntegerArray
AtomicLongArray
AtomicReferenceArray
```

### 3. 引用类型原子类

```java
AtomicReference<V>
AtomicMarkableReference<V>
AtomicStampedReference<V>
```

## CAS 的优缺点

**优点**：
- 无锁操作，性能高
- 避免死锁

**缺点**：
- ABA 问题
- 自旋消耗 CPU
- 只能保证单个变量的原子性

## 总结

CAS 是并发编程中非常重要的技术，理解其原理对于编写高效的并发代码至关重要。