# 接口文档

> 本文档记录系统对外暴露的 REST API。接口文档优先使用 SpringDoc OpenAPI 自动生成，本文件作为入口与约定说明。

---

## 文档入口

- **Swagger UI**：`http://{host}:{port}/swagger-ui.html`
- **OpenAPI JSON**：`http://{host}:{port}/v3/api-docs`

---

## 认证方式

- **Bearer Token**：在请求头中加入 `Authorization: Bearer {token}`
- Token 通过 `POST /api/auth/login` 获取

---

## 通用约定

### 请求头

| Header | 必须 | 说明 |
|--------|------|------|
| `Authorization` | 是 | Bearer Token |
| `Content-Type` | 是 | `application/json` |

### 通用响应结构

```json
{
  "code": 0,
  "message": "success",
  "data": { }
}
```

| code | 说明 |
|------|------|
| 0 | 成功 |
| 400 | 请求参数错误 |
| 401 | 未认证 |
| 403 | 无权限 |
| 500 | 服务器内部错误 |

### 分页响应

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "list": [ ],
    "total": 100,
    "page": 1,
    "pageSize": 20
  }
}
```

---

## 核心接口列表

### 认证

#### POST /api/auth/login

登录获取 Token。

**请求体**：

```json
{
  "username": "string",
  "password": "string"
}
```

**响应**：

```json
{
  "code": 0,
  "data": {
    "token": "eyJhbGciOiJIUzI1NiJ9...",
    "expiresIn": 86400
  }
}
```

---

### 订单

#### POST /api/orders

创建订单。

**请求体**：

```json
{
  "items": [
    { "productId": 1, "quantity": 2 }
  ]
}
```

**响应**：

```json
{
  "code": 0,
  "data": {
    "orderId": 123,
    "orderNo": "ORD20260410001"
  }
}
```

---

## 错误码说明

| 错误码 | 说明 |
|--------|------|
| 10001 | 库存不足 |
| 10002 | 订单不存在 |
| 10003 | 订单状态不允许取消 |

---

## 相关文档

- [SPEC.md](SPEC.md)
- [DATABASE.md](DATABASE.md)
