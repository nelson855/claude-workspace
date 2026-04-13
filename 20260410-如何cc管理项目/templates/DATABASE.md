# 数据库设计

> 本文档描述核心数据库表结构、主外键关系与索引设计。详细字段字典请参考 migration 文件或自动生成的 schema 文档。

---

## 核心表概览

| 表名 | 说明 | 主键 | 外键 |
|------|------|------|------|
| `t_user` | 用户表 | id | - |
| `t_order` | 订单表 | id | user_id |
| `t_order_item` | 订单明细表 | id | order_id, product_id |
| `t_product` | 商品表 | id | - |

---

## 核心表结构

### t_user（用户表）

| 字段 | 类型 | 说明 | 约束 |
|------|------|------|------|
| id | bigint | 主键 | PK, AUTO_INCREMENT |
| username | varchar(64) | 用户名 | NOT NULL, UNIQUE |
| password | varchar(128) | 密码（加密存储） | NOT NULL |
| email | varchar(128) | 邮箱 | UNIQUE |
| status | tinyint | 状态：0=禁用 1=正常 | DEFAULT 1 |
| created_at | datetime | 创建时间 | DEFAULT CURRENT_TIMESTAMP |
| updated_at | datetime | 更新时间 | ON UPDATE CURRENT_TIMESTAMP |

**索引**：`idx_username(username)`

---

### t_order（订单表）

| 字段 | 类型 | 说明 | 约束 |
|------|------|------|------|
| id | bigint | 主键 | PK, AUTO_INCREMENT |
| order_no | varchar(32) | 订单号 | NOT NULL, UNIQUE |
| user_id | bigint | 下单用户 | FK → t_user.id |
| total_amount | decimal(12,2) | 订单总金额 | NOT NULL |
| status | tinyint | 订单状态 | NOT NULL |
| created_at | datetime | 创建时间 | DEFAULT CURRENT_TIMESTAMP |
| updated_at | datetime | 更新时间 | ON UPDATE CURRENT_TIMESTAMP |

**索引**：`idx_order_no(order_no)`, `idx_user_id(user_id)`

---

### t_order_item（订单明细表）

| 字段 | 类型 | 说明 | 约束 |
|------|------|------|------|
| id | bigint | 主键 | PK, AUTO_INCREMENT |
| order_id | bigint | 所属订单 | FK → t_order.id |
| product_id | bigint | 商品 ID | FK → t_product.id |
| price | decimal(10,2) | 单价 | NOT NULL |
| quantity | int | 数量 | NOT NULL |

**索引**：`idx_order_id(order_id)`

---

## 主外键关系

```
t_user (1) ─── (N) t_order
t_order (1) ─── (N) t_order_item
t_product (1) ─── (N) t_order_item
```

---

## 迁移规范

- 所有表结构变更必须通过 Flyway / Liquibase migration 管理
- migration 文件命名规范：`V{version}__{description}.sql`
- 禁止手动修改生产数据库

---

## 相关文档

- [SPEC.md](SPEC.md)
- [ARCHITECTURE.md](ARCHITECTURE.md)
