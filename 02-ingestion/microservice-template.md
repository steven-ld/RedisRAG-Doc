---
id: microservice-template
title: 微服务总结模板
description: 微服务总结文档的模板
category: ingestion
tags:
  - template
  - microservice
status: published
createdAt: 2026-03-25
updatedAt: 2026-03-25
---

# 微服务总结模板

## Frontmatter

```yaml
---
id: service-name-summary
title: 服务名称总结
description: 服务的核心功能、API 列表和变更记录
category: microservice
tags:
  - service
  - api
status: published
createdAt: 2026-03-25
updatedAt: 2026-03-25
---
```

## 正文结构

```markdown
# 服务名称总结

## 功能概述

服务的核心职责和业务目标。

## API 列表

| 方法 | 路径 | 描述 |
|------|------|------|
| GET  | /users | 获取用户列表 |
| POST | /users | 创建用户 |

## 部署配置

- 端口: 8080
- 健康检查: /health
- 日志级别: info

## 变更记录

- 2026-03-25: 初始版本
```
