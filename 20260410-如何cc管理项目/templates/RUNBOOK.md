# 运维手册

> 本文档记录生产环境的日常运维操作、常见故障处理流程与应急预案。

---

## 基础信息

- **应用名称**：
- **当前版本**：
- **部署环境**：
- **SRE 负责人**：

---

## 日常健康检查

### 检查清单

- [ ] 应用进程是否正常运行
- [ ] 健康检查端点是否返回 200
- [ ] 数据库连接是否正常
- [ ] Redis 连接是否正常（如使用）
- [ ] 日志中是否有 ERROR 级别异常
- [ ] 磁盘空间是否充足
- [ ] 内存使用率是否在正常范围

### 检查命令

```bash
# 进程状态
ps aux | grep java

# 健康检查
curl http://localhost:8080/actuator/health

# 数据库连接池状态（通过 actuator 端点）
curl http://localhost:8080/actuator/metrics/hikari.pool.active.connections

# Redis 连接测试
redis-cli ping
```

---

## 常见故障处理

### 故障一：服务无法启动

**症状**：JAR 启动后立即退出，OOMKilled，或端口已被占用。

**排查步骤**：

1. 检查端口占用：`netstat -tlnp | grep 8080`
2. 检查内存：`dmesg | grep -i oom`
3. 检查启动日志中的具体报错

**常见原因**：
- 环境变量未正确设置
- 数据库连接失败（网络不通、密码错误）
- 端口被占用

---

### 故障二：接口响应缓慢或超时

**症状**：用户反馈接口超时，大量请求堆积。

**排查步骤**：

1. 检查数据库慢查询日志
2. 检查 Redis 是否存在 big key 或热 key
3. 检查连接池配置：`show processlist`（MySQL）
4. 检查应用线程堆栈：是否有死锁或长时间阻塞

**常见原因**：
- 慢查询（缺索引、查询写法问题）
- Redis 热 key / big key
- 连接池耗尽
- Full GC 导致停顿

---

### 故障三：内存持续增长

**症状**：进程内存使用率不断上升，频繁 Full GC。

**排查步骤**：

1. 拉取堆转储：`jmap -dump:format=b,file=heap.hprof {pid}`
2. 分析堆内存使用情况
3. 检查是否存在内存泄漏（常见：静态集合、短生命周期对象被长期引用）

---

## 应急响应

### 服务故障应急预案

1. **立即止血**：
   - 如果有备用实例，切换流量
   - 如果是单实例，考虑降级非核心功能

2. **通报**：
   - 通知相关团队和负责人
   - 创建 incident 记录

3. **排查与修复**

4. **复盘**

---

## 日志分析

### 常用日志查看命令

```bash
# 实时查看错误日志
tail -f logs/error.log | grep ERROR

# 统计 ERROR 数量
grep -c ERROR logs/app.log

# 查看某个时间范围的日志
sed -n '/2026-04-10 10:00:00/,/2026-04-10 11:00:00/p' logs/app.log
```

---

## 备份与恢复

### 数据库备份

```bash
# MySQL 全量备份
mysqldump -h {host} -u {user} -p {dbname} > backup_{date}.sql

# 恢复
mysql -h {host} -u {user} -p {dbname} < backup_{date}.sql
```

---

## 相关文档

- [DEPLOYMENT.md](DEPLOYMENT.md)
- [DATABASE.md](DATABASE.md)
