---
id: valid-article
title: 合规文章示例
description: 展示一篇会被 RedisRAG 正常同步的文章
category: examples
tags:
  - example
  - published
status: published
createdAt: 2026-03-25
updatedAt: 2026-03-25
---

# 合规文章示例

## 背景

这是一篇完全符合规则的示例文章。

## 方案

它位于 `03-examples/` 目录，文件名和 `id` 一致，标题和 H1 一致，状态为 `published`。

## 结果

同步器会把它写入 Redis，并附带路径、校验和和仓库标识。
