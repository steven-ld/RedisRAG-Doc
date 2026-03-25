---
id: microservice-summary-arch
title: 微服务总结架构
description: 云环境微服务日志的自动总结与 RAG 同步架构
category: architecture
tags:
  - microservice
  - summarization
  - rag
  - cloud
status: published
createdAt: 2026-03-25
updatedAt: 2026-03-25
---

# 微服务总结架构

## 背景

云环境中的微服务产生大量日志、API 文档和变更记录，人工整理成本高。

## 方案

通过定时任务扫描微服务仓库，提取关键信息（API 列表、变更日志、部署配置），生成总结文档，同步到 RAG。

## 架构

```text
cloud-rag-doc/
├── 01-architecture/     # 架构文档
├── 02-ingestion/        # 同步器与解析逻辑
├── 03-examples/         # 示例文档
└── assets/              # 图片资源
```

## 数据流

1. **扫描** - 定时拉取微服务仓库（Git）
2. **提取** - 解析 `openapi.yaml`、`CHANGELOG.md`、`Dockerfile` 等
3. **总结** - 生成标准化 Markdown 文档（带 frontmatter）
4. **同步** - 写入 Redis，支持 RAG 检索

## 规则

- 文档必须带 frontmatter；
- `id` 采用 `service-name-summary` 格式；
- `category` 统一为 `microservice`；
- `status` 为 `published` 才入库。
