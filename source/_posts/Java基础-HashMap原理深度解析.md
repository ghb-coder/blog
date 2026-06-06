---
title: Java基础 | HashMap 原理深度解析
date: 2024-01-20 10:00:00
categories:
  - 软件开发
  - Java基础
tags:
  - Java基础
  - HashMap
  - 数据结构
---

## HashMap 概述

HashMap 是 Java 中最常用的数据结构之一，基于哈希表实现，提供高效的插入、删除和查找操作。

## 核心原理

### 1. 数据结构

HashMap 在 JDK 1.8 之后采用 **数组 + 链表 + 红黑树** 的结构：

```java
// 核心存储结构
transient Node<K,V>[] table;

// Node 节点结构
static class Node<K,V> implements Map.Entry<K,V> {
    final int hash;
    final K key;
    V value;
    Node<K,V> next;
}
```

### 2. 哈希算法

```java
static final int hash(Object key) {
    int h;
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
}
```

**设计要点**：
- 将 hashCode 的高 16 位与低 16 位进行异或运算
- 减少哈希冲突，让高位也参与运算

### 3. 扩容机制

当 `size > capacity * loadFactor` 时触发扩容：

```java
// 默认负载因子
static final float DEFAULT_LOAD_FACTOR = 0.75f;

// 扩容逻辑
final Node<K,V>[] resize() {
    // 新容量为原容量的 2 倍
    int newCap = oldCap << 1;
    // 重新计算每个元素的位置
}
```

### 4. 链表转红黑树

当链表长度超过阈值（默认为 8）且数组长度大于 64 时，链表转为红黑树：

```java
// 链表转红黑树
final void treeifyBin(Node<K,V>[] tab, int hash) {
    // 将链表转换为红黑树
}
```

## 线程安全性

⚠️ **HashMap 不是线程安全的**！在并发场景下可能出现：
- 死循环（JDK 1.7）
- 数据丢失
- 数据覆盖

**解决方案**：
- 使用 `ConcurrentHashMap`
- 使用 `Collections.synchronizedMap()`

## 总结

HashMap 是 Java 集合框架中非常重要的数据结构，理解其底层原理对于编写高效代码至关重要。