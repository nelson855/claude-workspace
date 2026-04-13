# 部署文档

> 本文档描述如何打包、部署、启动服务，以及关键配置说明。

---

## 环境要求

- **Java 版本**：17
- **内存**：最低 2G，推荐 4G+
- **数据库**：MySQL 8.0 / PostgreSQL 16
- **Redis**：如使用的话
- **操作系统**：Linux（Ubuntu 20.04+）或 Windows Server

---

## 构建

```bash
# 本地打包
mvn clean package -DskipTests

# 生成 fat jar
ls target/*.jar
```

---

## 部署方式

### 方式一：直接 JAR 启动

```bash
java -jar app.jar \
  --spring.profiles.active=prod \
  --server.port=8080
```

### 方式二：Docker 部署

```bash
# 构建镜像
docker build -t myapp:latest .

# 运行容器
docker run -d -p 8080:8080 \
  -e SPRING_PROFILES_ACTIVE=prod \
  -e DB_HOST=localhost \
  myapp:latest
```

---

## 关键环境变量

| 变量名 | 说明 | 示例值 |
|--------|------|--------|
| `SPRING_PROFILES_ACTIVE` | 激活的 Spring Profile | `dev` / `test` / `prod` |
| `DB_HOST` | 数据库地址 | `10.0.0.1:3306` |
| `DB_NAME` | 数据库名 | `myapp_db` |
| `DB_USERNAME` | 数据库用户名 | `app_user` |
| `DB_PASSWORD` | 数据库密码 | （保密） |
| `REDIS_HOST` | Redis 地址 | `10.0.0.2:6379` |
| `LOG_PATH` | 日志路径 | `/var/log/myapp` |

---

## 健康检查

- **健康检查端点**：`GET /actuator/health`
- **就绪探针**：`GET /actuator/health/readiness`
- **存活探针**：`GET /actuator/health/liveness`

---

## 日志

- **日志位置**：`./logs/` 或 `${LOG_PATH}/`
- **日志级别调整**：通过 `logging.level.*` 配置
- **日志格式**：包含时间戳、日志级别、线程名、类名、请求 TraceID

---

## 滚动更新（K8s / Docker Swarm）

（如适用）

```yaml
# 示例 K8s deployment spec
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
```

---

## 回滚方案

```bash
# Docker 回滚
docker pull myapp:previous-tag
docker stop myapp && docker rm myapp
docker run -d ... myapp:previous-tag

# K8s 回滚
kubectl rollout undo deployment/myapp
```

---

## 相关文档

- [ARCHITECTURE.md](ARCHITECTURE.md)
- [DATABASE.md](DATABASE.md)
