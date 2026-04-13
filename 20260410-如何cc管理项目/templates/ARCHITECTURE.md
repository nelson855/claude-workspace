# 架构设计

> 本文档描述系统的整体架构、核心模块职责与数据流向。

---

## 系统架构图

（用文字 + ASCII 或 Mermaid 描述系统架构）

```
请求入口
    │
    ▼
[Gateway / Nginx]
    │
    ▼
[Spring Boot Application]
  ├── Controller 层
  ├── Service 层
  ├── Repository 层
  └── Infrastructure 层
    │
    ├── MySQL
    ├── Redis
    └── MQ
```

---

## 核心模块职责

### 模块名称

- **职责**：这个模块负责什么
- **边界**：只做什么、不做什么
- **对外接口**：暴露给其他模块的调用方式

---

## 数据流向

### 典型业务请求的完整路径

以"用户下单"为例：

```
客户端 POST /api/orders
    → OrderController
    → OrderService（事务边界）
    → OrderRepository → MySQL
    → CouponService（扣减优惠券）
        → Redis（检查库存）
    → InventoryService（扣减库存）
        → MQ（异步通知）
    → 返回响应
```

---

## 技术选型说明

### 为什么用这个技术

| 组件 | 选型 | 原因 |
|------|------|------|
| Spring Boot | 3.x | 生态成熟，团队熟悉 |
| MySQL | 8.0 | 事务支持好，有序数据存储 |
| Redis | - | 缓存热点数据、Session 存储 |
| RabbitMQ | - | 异步解耦、订单完成后通知下游 |

---

## 部署架构

（简要描述生产环境的部署结构：多少实例、是否多机房、是否有负载均衡等）

---

## 扩展性说明

- 当前系统支持的最大并发量：____
- 水平扩展方案：____
- 未来可能的拆服务方向：____

---

## 相关文档

- [CLAUDE.md](../CLAUDE.md)
- [DATABASE.md](DATABASE.md)
- [DEPLOYMENT.md](DEPLOYMENT.md)
