# 项目名称

## 项目概述
- 这个系统解决什么业务问题
- 谁在使用它
- 当前处于什么阶段（MVP / 内部试运行 / 生产）

## 技术栈
- Java 17
- Spring Boot 3.x
- Spring Web / Spring Data JPA / MyBatis（按实际情况选择）
- MySQL 8 / PostgreSQL 16
- Redis
- MQ（如 RabbitMQ / Kafka，按需）
- 构建工具：Maven / Gradle

## 运行与调试
- 启动：`mvn spring-boot:run` 或 `./mvnw spring-boot:run`
- 测试：`mvn test`
- 打包：`mvn clean package`
- 常用环境变量说明（DB 地址、Redis 地址等关键配置）

## 项目结构
- `controller`：对外 REST 接口
- `service`：业务逻辑与流程编排
- `domain/model`：核心领域对象
- `repository`：数据库访问
- `infrastructure`：外部系统集成（第三方 SDK、MQ 消费者等）
- `resources/db/migration`：数据库迁移脚本（Flyway / Liquibase）

## 关键开发约定
- **API 返回结构**：统一响应体格式（如 `{ code, data, message }`）
- **异常处理**：统一异常结构，使用 `@ControllerAdvice` 全局处理
- **DTO / Entity 边界**：DTO 用于接口层，不直接暴露 JPA Entity
- **事务原则**：写操作默认加事务，只读操作不加
- **日志规范**：记录关键业务操作日志，敏感信息脱敏
- **测试策略**：核心业务逻辑必须有单元测试，状态变更流程补充集成测试

## 当前重点
- 当前正在优先推进 ______ 模块
- 涉及 ______ 的代码修改需要特别谨慎
- 技术约束：______

## 相关文档
- [README.md](../README.md)
- [docs/SPEC.md](SPEC.md)
- [docs/ARCHITECTURE.md](ARCHITECTURE.md)
- [docs/DATABASE.md](DATABASE.md)
- [docs/DEPLOYMENT.md](DEPLOYMENT.md)
