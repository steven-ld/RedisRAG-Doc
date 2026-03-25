---
id: rag-sync-spec
title: Git 文档同步规范
description: 说明 RedisRAG 如何从 Git 文档仓库拉取并同步合规文章
category: architecture
tags:
  - sync
  - git
  - rag
status: published
createdAt: 2026-03-25
updatedAt: 2026-03-25
---

# Git 文档同步规范

## 背景

手工把文档逐条录入 RAG 成本高，而且很难做版本管理和批量修订。

## 方案

RedisRAG 以 Git 仓库作为文档唯一真源。应用启动时先 clone 或 pull，再扫描合规 Markdown，把已发布文章写入 Redis。

## 规则

- 文档必须带 frontmatter；
- `id` 必须稳定且唯一；
- `category` 必须与目录一致；
- 文件名必须与 `id` 一致；
- `draft` 文章不会同步。

## 风险

如果修改文章时破坏了 frontmatter，本次同步会保留旧数据，并在状态接口里返回校验错误。
