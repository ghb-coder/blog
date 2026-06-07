---
title: Java基础 | HashMap 原理深度解析
date: 2024-01-20 10:00:00
categories: 技术文章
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

- **数组**：作为哈希表的主体，存储链表或红黑树的头节点
- **链表**：处理哈希冲突，当链表长度超过阈值（默认8）时转为红黑树
- **红黑树**：优化查询性能，将时间复杂度从 O(n) 降为 O(log n)

### 2. 哈希函数

```java
static final int hash(Object key) {
    int h;
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
}
```

通过将 hashCode 的高 16 位与低 16 位异或，减少哈希冲突。

### 3. 扩容机制

当元素数量超过 `容量 * 负载因子`（默认 0.75）时，触发扩容：

- 容量翻倍
- 重新计算每个元素的位置
- JDK 1.8 优化了扩容时的 rehash 过程