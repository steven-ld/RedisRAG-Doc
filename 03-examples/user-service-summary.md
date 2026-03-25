---
id: user-service-summary
title: 用户服务总结
description: 用户管理服务的 API 和部署信息
category: examples
tags:
  - user
  - api
  - example
status: published
createdAt: 2026-03-25
updatedAt: 2026-03-25
---

# 用户服务总结

## 功能概述

提供用户注册、登录、信息查询等核心功能。

## API 列表

| 方法 | 路径 | 描述 |
|------|------|------|
| GET  | /api/v1/users | 获取用户列表 |
| GET  | /api/v1/users/{id} | 获取用户详情 |
| POST | /api/v1/users | 创建用户 |
| PUT  | /api/v1/users/{id} | 更新用户 |
| DELETE | /api/v1/users/{id} | 删除用户 |

## 部署配置

- 端口: 8080
- 健康检查: /health
- 日志级别: info
- 数据库: PostgreSQL

## 变更记录

- 2026-03-25: 初始版本，支持基础 CRUD
