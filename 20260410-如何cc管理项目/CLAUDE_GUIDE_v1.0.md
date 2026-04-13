# Claude Code 管理 Java 后端项目指南 V1.0

> 面向 Java / Spring Boot 项目，目标是同时满足：
> 1. AI 能快速接管项目、分析需求、辅助编码
> 2. 新人能快速理解系统、上手开发
> 3. 文档不依赖纯手工维护，而是尽量融入日常开发流程
>
> 日期：2026-04-10

---

## 目录

1. [先统一概念：CLAUDE.md 和 .claude 不是一回事](#1-先统一概念claudemd-和-claude-不是一回事)
2. [用 CLAUDE.md 管项目：写什么、怎么写、什么时候写](#2-用-claudemd-管项目写什么怎么写什么时候写)
3. [除了 CLAUDE.md，还应该维护哪些文档](#3-除了-claudemd还应该维护哪些文档)
4. [如何让 Claude Code 帮你维护文档，而不是全靠手写](#4-如何让-claude-code-帮你维护文档而不是全靠手写)
5. [面向 Java 后端项目的推荐文档体系 V1](#5-面向-java-后端项目的推荐文档体系-v1)
6. [开发前 / 开发中 / 开发后 的实际工作流](#6-开发前--开发中--开发后-的实际工作流)
7. [可直接落地的模板与提示词](#7-可直接落地的模板与提示词)
8. [最后给你的建议：先做轻量版，再逐步增强](#8-最后给你的建议先做轻量版再逐步增强)

---

## 1. 先统一概念：CLAUDE.md 和 .claude 不是一回事

这是很多人一开始最容易混淆的地方。

### 1.1 CLAUDE.md 是什么

`CLAUDE.md` 是**项目根目录下的项目说明 / AI 上下文文件**。

Claude Code 进入项目目录后，会优先读取它，用来理解：
- 这个项目是干什么的
- 技术栈是什么
- 代码怎么组织
- 团队有哪些约定
- 当前阶段最重要的开发原则是什么

你可以把它理解为：

> “给 AI 和新同事看的项目作战地图”

它不是接口文档，不是数据库设计文档，也不是需求池本身。
它的核心作用是：**让 Claude Code 快速进入正确上下文。**

### 1.2 .claude 是什么

`.claude/` 是 Claude Code 的**配置与扩展目录**，常见内容包括：

```text
.claude/
├── commands/        # 自定义 slash commands
├── settings.json    # 项目级配置、hooks 等
└── memory/          # 可选的补充记忆文件
```

所以：

- `CLAUDE.md`：告诉 AI “这个项目是什么、怎么协作”
- `.claude/commands`：把高频操作做成命令
- `.claude/settings.json`：配置自动化行为
- `.claude/memory/`：放补充型记忆，不适合写进 CLAUDE.md 的内容

### 1.3 一个实用判断标准

如果一段内容主要回答下面这些问题，就更适合写进 `CLAUDE.md`：
- 这个项目做什么？
- 代码主要怎么分层？
- 现在最重要的开发约束是什么？
- 团队希望 Claude Code 以什么方式协助？

如果一段内容主要回答下面这些问题，就不该堆进 `CLAUDE.md`：
- 某个 API 的完整字段定义是什么？
- 某张表每个字段含义是什么？
- 某个需求的详细流程图是什么？

这些应分别进入 `API.md`、`DATABASE.md`、`SPEC.md`、`ARCHITECTURE.md` 等更专门的文档。

---

## 2. 用 CLAUDE.md 管项目：写什么、怎么写、什么时候写

### 2.1 CLAUDE.md 的职责边界

对于 Java 后端项目，`CLAUDE.md` 最适合承担 5 类信息：

1. **项目定位**
2. **技术栈与运行方式**
3. **核心目录与模块职责**
4. **开发规范与协作约定**
5. **当前阶段的重点和限制**

它应该帮助 Claude Code 在几分钟内回答下面的问题：
- 我现在面对的是单体应用还是微服务？
- 入口模块在哪？
- Controller / Service / Repository 是怎么分层的？
- 异常处理、日志、事务、测试有什么约定？
- 这个阶段优先追求“快速迭代”还是“生产稳定性”？

### 2.2 不应该写什么

`CLAUDE.md` 不适合承载：

- 大量接口字段明细
- 全量数据库字段字典
- 每个类的逐行解释
- 已经能从代码直接看出来的低层事实
- 高频变动、细碎到每天都要改的任务状态

原则只有一句：

> 写“帮助理解与决策”的元信息，不写“代码已经表达得很清楚”的重复信息。

### 2.3 什么时候创建

**建议：项目初始化当天就创建。**

不要等项目完成了再补。

因为 `CLAUDE.md` 不是结项文档，而是整个项目过程中的协作上下文。越早写，越能让后续每次和 Claude Code 的配合都更稳定。

### 2.4 什么时候更新

不需要每次提交都更新，但下面这些场景建议更新：

| 场景 | 是否建议更新 CLAUDE.md | 说明 |
|---|---|---|
| 新增重要模块 | 是 | 比如新增订单、支付、库存等一级业务能力 |
| 技术栈变化 | 是 | 比如引入 Redis、MQ、Flyway、OpenSearch |
| 架构变化 | 是 | 比如单体拆模块、增加异步流程、引入多租户 |
| 开发规范变化 | 是 | 比如统一异常结构、统一 API 返回体 |
| 需求文案修改 | 否 | 优先更新 SPEC.md |
| 接口字段增加 | 通常否 | 优先更新 API 文档 / OpenAPI |
| 表字段微调 | 通常否 | 优先更新 migration / DATABASE.md |

### 2.5 推荐写法：按“稳定程度”组织，而不是按时间流水账组织

很多人把 `CLAUDE.md` 写成：
- 今天加了 A
- 明天改了 B
- 后天修了 C

这很快就失效了。

更好的方式是按稳定结构写：

- 项目概述
- 技术栈
- 模块结构
- 关键约定
- 当前状态
- 常用命令
- 相关文档索引

这样即使项目发展很快，文档也不会迅速变成噪音。

### 2.6 Java 后端项目的 CLAUDE.md 推荐模板

完整模板文件：[templates/CLAUDE.md](templates/CLAUDE.md)

模板包含以下章节，可直接复制到项目根目录使用：
- 项目概述
- 技术栈
- 运行与调试
- 项目结构
- 关键开发约定
- 当前重点
- 文档索引

### 2.7 一句话总结

`CLAUDE.md` 的最佳定位不是“项目百科全书”，而是：

> “让 Claude Code 第一次进入项目时，就知道该怎么看代码、按什么规则动手。”

---

## 3. 除了 CLAUDE.md，还应该维护哪些文档

你的目标很明确：

### 目标 A：AI 可以轻松接管项目，分析需求并编码
### 目标 B：新人可以快速上手

要达成这两个目标，单靠 `CLAUDE.md` 不够，需要一套**职责清晰、互相配合**的文档体系。

### 3.1 最小可行文档集合（推荐）

如果你是一个中小型 Java 后端项目，建议至少有以下 6 份：

1. `README.md`
2. `CLAUDE.md`
3. `docs/SPEC.md`
4. `docs/ARCHITECTURE.md`
5. `docs/DEPLOYMENT.md`
6. `docs/DATABASE.md`

如果项目已经进入多人协作或生产期，再追加：

7. `docs/API.md` 或 OpenAPI 文档入口
8. `docs/CHANGELOG.md`
9. `docs/decisions/*.md`（ADR）
10. `docs/RUNBOOK.md`（运维 / 故障处理手册）

### 3.2 每份文档解决什么问题

#### README.md

面向：第一次接触项目的人。

回答的问题：
- 这是什么项目？
- 怎么在本地跑起来？
- 文档从哪里看？

#### CLAUDE.md

面向：Claude Code 与长期协作者。

回答的问题：
- 这个项目的整体结构是什么？
- 协作规则是什么？
- Claude 应该如何理解这个仓库？

#### SPEC.md

面向：需求分析、任务拆解、功能对齐。

回答的问题：
- 已完成什么？
- 正在做什么？
- 接下来计划做什么？
- 每个功能的边界是什么？

这是 AI 做需求理解和开发规划时最关键的文件之一。

#### ARCHITECTURE.md

面向：系统设计理解。

回答的问题：
- 模块是如何协作的？
- 请求和数据是如何流动的？
- 为什么这样分层和选型？

#### DATABASE.md

面向：数据层理解。

回答的问题：
- 核心表有哪些？
- 主外键关系是什么？
- 哪些表是核心业务事实表？
- 迁移规范是什么？

#### DEPLOYMENT.md

面向：环境部署与运行维护。

回答的问题：
- 如何打包、部署、启动？
- 环境变量有哪些？
- 健康检查在哪？
- 日志怎么看？

#### API.md / OpenAPI

面向：前后端联调、第三方集成、接口核对。

回答的问题：
- 提供哪些接口？
- 请求响应结构是什么？
- 错误码如何定义？

如果你已有 SpringDoc / OpenAPI，完全可以不手写全量接口，只在文档里写入口地址与约定。

#### CHANGELOG.md

面向：版本演进记录。

回答的问题：
- 最近一个版本新增了什么、修复了什么、变更了什么？

#### decisions/ADR

面向：技术选型追溯。

回答的问题：
- 为什么选 Redis 而不是本地缓存？
- 为什么从 MySQL 切 PostgreSQL？
- 为什么采用事件驱动而不是同步调用？

### 3.3 针对“AI 接管”和“新人上手”的映射关系

| 文档 | AI 接管价值 | 新人上手价值 |
|---|---|---|
| README.md | 中 | 高 |
| CLAUDE.md | 高 | 中 |
| SPEC.md | 高 | 高 |
| ARCHITECTURE.md | 高 | 高 |
| DATABASE.md | 高 | 中 |
| API.md / OpenAPI | 高 | 高 |
| DEPLOYMENT.md | 中 | 高 |
| ADR | 中 | 中 |
| CHANGELOG.md | 中 | 中 |

如果你问“优先级怎么排”，我的建议是：

**第一优先级**
- README.md
- CLAUDE.md
- SPEC.md

**第二优先级**
- ARCHITECTURE.md
- DATABASE.md
- DEPLOYMENT.md

**第三优先级**
- API.md / OpenAPI
- ADR
- CHANGELOG.md

---

## 4. 如何让 Claude Code 帮你维护文档，而不是全靠手写

这是最关键的一部分。

你的目标不是“文档越多越好”，而是：

> 让文档维护成为开发流程的一部分，并尽可能由 Claude Code 基于代码变更来协助完成。

### 4.1 先接受一个现实：不是所有文档都该纯手写

对于 Java 后端项目，建议把文档分成两类：

#### A. 高层语义文档：适合 Claude 辅助维护

例如：
- `CLAUDE.md`
- `SPEC.md`
- `ARCHITECTURE.md`
- `CHANGELOG.md`
- `ADR`

这些文档强调“解释、总结、约束、决策”，Claude 很适合帮你整理和更新。

#### B. 事实型文档：尽量从代码或工具生成

例如：
- API 文档：优先 OpenAPI / SpringDoc
- 数据库结构：优先 migration + schema 导出 + 高层 DATABASE.md
- 部署配置：优先脚本 / Dockerfile / CI 配置 + DEPLOYMENT.md 补充说明

换句话说：

- **机器能生成的，不要手抄**
- **需要判断与归纳的，交给 Claude 辅助**

### 4.2 文档维护的三个时点

#### 一、开发前

让 Claude Code 做的事：
- 读取当前代码和文档
- 帮你梳理项目现状
- 帮你把新需求写进 `SPEC.md`
- 判断是否需要更新 `CLAUDE.md` 或 `ARCHITECTURE.md`
- 如果涉及技术选型，补一份 ADR 草案

你可以这样提：

```text
我准备开始做“订单取消”功能。
请先基于当前代码和文档，做 3 件事：
1. 总结当前项目状态
2. 判断这次需求会影响哪些文档
3. 先给出对 SPEC.md 的更新草案
```

#### 二、开发中

让 Claude Code 做的事：
- 在完成某个模块后，检查代码变更影响了哪些文档
- 自动补充 `SPEC.md`、`CHANGELOG.md`
- 如果引入了新模块或新约束，再更新 `CLAUDE.md`
- 如果引入新表、新迁移、新索引，再更新 `DATABASE.md`

你可以这样提：

```text
我刚完成了订单取消功能。
请检查这次代码改动，并同步更新：
- docs/SPEC.md
- docs/CHANGELOG.md
- docs/DATABASE.md（如果有数据结构变化）
如果本次改动没有影响某份文档，请明确说明原因。
```

#### 三、开发后

让 Claude Code 做的事：
- 做一次“代码与文档一致性检查”
- 整理本次版本的变更摘要
- 生成发布说明 / 测试说明
- 帮你判断 `CLAUDE.md` 有没有过时

你可以这样提：

```text
请对比当前代码和现有文档，检查是否存在：
1. 已实现但未记录的功能
2. 文档仍保留但代码已删除的内容
3. CLAUDE.md 中已经过时的项目说明
最后给出建议修改，并直接更新文档。
```

### 4.3 不要追求“每写一行代码就更新文档”

这是最容易把流程搞重的误区。

真正适合更新文档的节点是：
- 一个完整功能完成后
- 一个 PR 完成后
- 一个模块边界变化后
- 一次技术选型落定后
- 一次发布前后

也就是说，文档更新应以**功能闭环**为单位，而不是以**单次保存文件**为单位。

### 4.4 建议把高频动作做成 Claude Code 的固定工作流

你完全可以把常见操作变成固定 prompt 或自定义命令，例如：

#### /sync-spec
用途：功能开发完成后，同步需求文档

#### /sync-architecture
用途：模块或流程变化后，同步架构文档

#### /sync-docs
用途：统一检查当前改动对多个文档的影响

#### /project-snapshot
用途：生成一份当前项目状态摘要，方便自己或新人接手

这些可以放进 `.claude/commands/` 里，减少每次重复描述背景。

### 4.5 自动化的正确目标

不是“让 AI 自动写所有文档”。

而是：

1. **Claude 负责发现文档影响范围**
2. **Claude 负责生成草稿与更新内容**
3. **你只负责确认关键判断是否正确**

最好的协作模式不是“你写、AI看”，也不是“AI写、你不看”，而是：

> “Claude 先起草并同步，你做最后的业务校验。”

---

## 5. 面向 Java 后端项目的推荐文档体系 V1

下面是一套实用、不过度设计的目录方案。

```text
project-root/
├── CLAUDE.md
├── README.md
├── pom.xml
├── src/
├── docs/
│   ├── SPEC.md
│   ├── ARCHITECTURE.md
│   ├── DATABASE.md
│   ├── DEPLOYMENT.md
│   ├── API.md                # 或写成 OpenAPI 入口说明
│   ├── CHANGELOG.md
│   ├── RUNBOOK.md            # 可选
│   └── decisions/
│       ├── adr-001-cache-strategy.md
│       └── adr-002-order-state-machine.md
└── .claude/
    ├── commands/
    │   ├── sync-docs.md
    │   ├── sync-spec.md
    │   └── project-snapshot.md
    └── settings.json
```

### 5.1 这套结构的优点

#### 对 AI 来说
- `CLAUDE.md` 给项目入口上下文
- `SPEC.md` 给需求边界
- `ARCHITECTURE.md` 给系统结构
- `DATABASE.md` 给数据模型
- `DEPLOYMENT.md` 给运行方式

Claude 能比较完整地理解项目，而不是只盯着代码片段。

#### 对新人来说
- `README.md` 先把项目跑起来
- `ARCHITECTURE.md` 理解系统全貌
- `SPEC.md` 理解业务范围
- `DATABASE.md` 理解核心实体

新人不需要从 Controller 一层层猜系统是干什么的。

### 5.2 对不同规模项目的建议

#### 个人项目 / 小型项目
至少维护：
- README.md
- CLAUDE.md
- docs/SPEC.md

#### 2-5 人项目
建议加上：
- docs/ARCHITECTURE.md
- docs/DATABASE.md
- docs/DEPLOYMENT.md

#### 中大型项目 / 多服务协作
建议再加上：
- API 文档入口
- ADR
- RUNBOOK
- 服务间边界说明
- 每个子模块单独的 CLAUDE.md 或模块说明

---

## 6. 开发前 / 开发中 / 开发后 的实际工作流

下面给你一套比较适合日常落地的流程。

### 6.1 开发前

目标：让 Claude Code 先建立上下文，再开工。

#### 你做什么
- 给出需求或任务描述
- 指出优先级、边界、是否涉及 DB / API / 架构变动

#### Claude 做什么
- 阅读 `CLAUDE.md` + 相关文档 + 相关代码
- 输出影响分析
- 更新 `SPEC.md`
- 必要时补充 `ARCHITECTURE.md` / ADR 草案

#### 示例提示词

```text
我要开始做“优惠券核销”功能。
请先完成以下事项：
1. 基于当前项目结构总结现状
2. 判断会影响哪些文档
3. 先更新 docs/SPEC.md
4. 如果需要新增模块职责或开发约束，再更新 CLAUDE.md
```

### 6.2 开发中

目标：在功能闭环时同步文档，而不是等到最后全忘了。

#### 推荐触发时机
- 一个业务功能完成
- 一个接口族完成
- 一次数据库迁移完成
- 一次核心流程改造完成

#### Claude 做什么
- 根据代码改动更新文档
- 标出哪些文档不需要更新
- 给出变更摘要，便于 PR 描述与 review

#### 示例提示词

```text
我刚完成了“优惠券核销”的主流程开发。
请根据当前代码改动：
1. 更新 docs/SPEC.md
2. 更新 docs/CHANGELOG.md
3. 如果涉及表结构或索引，更新 docs/DATABASE.md
4. 如果涉及模块职责变化，更新 CLAUDE.md
并说明每一份文档为什么要改或为什么不用改。
```

### 6.3 开发后

目标：确保代码、文档、项目认知保持一致。

#### Claude 做什么
- 扫描当前实现与文档差异
- 清理过时表述
- 生成项目状态快照
- 帮你沉淀给下一个人看的上下文

#### 示例提示词

```text
请做一次项目文档体检：
1. 找出代码已实现但文档未记录的功能
2. 找出文档已记录但代码中已不存在的内容
3. 检查 CLAUDE.md 是否仍准确反映当前项目结构与约束
4. 直接给出建议修改并更新对应文档
```

### 6.4 发布前

发布前是非常适合用 Claude 做文档收口的节点。

你可以要求 Claude：
- 生成版本变更摘要
- 整理测试清单
- 检查部署文档是否需要更新
- 更新 CHANGELOG
- 补充 RUNBOOK 中的注意事项

这比你回忆“这周到底改了什么”更可靠。

---

## 7. 模板文件与自定义命令

所有模板均已拆分为独立文件，可直接复制到对应项目位置使用。

### 7.1 文档模板

| 文档 | 模板文件路径 | 用途 |
|------|-------------|------|
| CLAUDE.md | [templates/CLAUDE.md](templates/CLAUDE.md) | 项目根目录的 AI 上下文文件 |
| SPEC.md | [templates/SPEC.md](templates/SPEC.md) | 功能需求与状态跟踪 |
| ARCHITECTURE.md | [templates/ARCHITECTURE.md](templates/ARCHITECTURE.md) | 系统架构与模块职责 |
| DATABASE.md | [templates/DATABASE.md](templates/DATABASE.md) | 数据库表结构与关系 |
| DEPLOYMENT.md | [templates/DEPLOYMENT.md](templates/DEPLOYMENT.md) | 部署与运行说明 |
| API.md | [templates/API.md](templates/API.md) | 接口文档入口与约定 |
| CHANGELOG.md | [templates/CHANGELOG.md](templates/CHANGELOG.md) | 版本变更记录 |
| RUNBOOK.md | [templates/RUNBOOK.md](templates/RUNBOOK.md) | 运维与故障处理手册 |
| ADR | [templates/decisions/ADR.md](templates/decisions/ADR.md) | 技术决策记录模板 |

### 7.2 自定义命令模板

这些命令文件放入项目 `.claude/commands/` 目录后，可通过 `/命令名` 直接调用：

| 命令 | 模板文件路径 | 触发时机 |
|------|-------------|---------|
| `/sync-docs` | [templates/.claude/commands/sync-docs.md](templates/.claude/commands/sync-docs.md) | 功能开发完成后，同步所有相关文档 |
| `/sync-spec` | [templates/.claude/commands/sync-spec.md](templates/.claude/commands/sync-spec.md) | 开始新功能或功能状态变化时，更新 SPEC.md |
| `/project-snapshot` | [templates/.claude/commands/project-snapshot.md](templates/.claude/commands/project-snapshot.md) | 项目交接、新人入职、定期盘点 |

### 7.3 使用方法

#### 文档模板使用方法

将模板文件复制到项目对应路径，替换其中的占位符即可使用：

```bash
# 示例：将 CLAUDE.md 模板复制到项目根目录
cp templates/CLAUDE.md /path/to/your-project/CLAUDE.md

# 示例：将 SPEC.md 模板复制到 docs 目录
cp templates/SPEC.md /path/to/your-project/docs/SPEC.md
```

#### 自定义命令使用方法

将命令模板文件复制到项目的 `.claude/commands/` 目录：

```bash
# 复制所有命令模板到项目
cp -r templates/.claude/commands/ /path/to/your-project/.claude/commands/
```

复制后，每次在项目中运行 Claude Code 时，直接输入 `/sync-docs`、`/sync-spec` 或 `/project-snapshot` 即可触发对应流程。

### 7.4 模板文件清单

所有模板文件统一存放在 [`templates/`](templates/) 目录下：

```
templates/
├── CLAUDE.md
├── SPEC.md
├── ARCHITECTURE.md
├── DATABASE.md
├── DEPLOYMENT.md
├── API.md
├── CHANGELOG.md
├── RUNBOOK.md
├── decisions/
│   └── ADR.md
└── .claude/
    └── commands/
        ├── sync-docs.md
        ├── sync-spec.md
        └── project-snapshot.md
```

---

## 8. 最后给你的建议：先做轻量版，再逐步增强

如果你现在就想落地，我建议不要一口气把所有文档都建满。

### 第一阶段：先把最关键的 3 份做好

先建：
- `README.md`
- `CLAUDE.md`
- `docs/SPEC.md`

这 3 份已经足以明显提升：
- Claude Code 的上下文质量
- 需求分析效率
- 新人上手速度

### 第二阶段：在项目复杂度上来后，再补 3 份

补充：
- `docs/ARCHITECTURE.md`
- `docs/DATABASE.md`
- `docs/DEPLOYMENT.md`

这时项目的“系统视角”就比较完整了。

### 第三阶段：把高频动作固化成 Claude 工作流

你可以把以下动作逐步固定下来：
- 开发前先让 Claude 更新 `SPEC.md`
- 功能完成后让 Claude 同步 `CHANGELOG.md`
- 架构变化后让 Claude 更新 `ARCHITECTURE.md`
- 发布前让 Claude 做一次“代码-文档一致性检查”

最后形成的理想状态是：

> 代码是事实来源，文档是高层认知，Claude Code 是你把两者持续对齐的执行器。

---

## 一句话版结论

如果你要用 Claude Code 真正管理 Java 后端项目，最实用的路线不是“写很多文档”，而是：

1. 用 `CLAUDE.md` 给 AI 建立项目级上下文
2. 用 `README + SPEC + ARCHITECTURE + DATABASE + DEPLOYMENT` 建立人类可理解的文档骨架
3. 用 Claude Code 在开发前、开发中、开发后持续同步这些文档
4. 尽量让事实型文档自动生成，让 Claude 重点维护高层语义文档

这样你才能同时做到：
- AI 更容易接管项目
- 新人更容易上手项目
- 文档不会因为维护成本过高而废掉

---

## Q&A

### Q1：Claude Code 如何知道代码变更了哪些内容？是靠文档，还是靠 Git？

**答案是：主要靠 Git，不靠文档。**

当你对 Claude Code 说"检查这次改动并更新文档"时，Claude Code 实际做的事是：

#### 第一步：读 Git 状态

```bash
git status        # 看到哪些文件被修改了
git diff --name-only  # 快速列出所有变更文件的路径
git diff          # 看到具体改了什么
```

通过 `git diff`，Claude 能看到：
- 新增了哪些文件
- 删除了哪些文件
- 哪些文件的内容变了
- 变更集中在哪些目录或模块

#### 第二步：推断影响范围

基于变更的文件路径和内容，Claude 会判断：
- 如果变更涉及 `src/main/java/.../controller/` → 可能需要更新 API 相关文档
- 如果变更涉及 `src/main/resources/db/migration/` → 需要更新 DATABASE.md
- 如果变更涉及新增模块目录 → 需要更新 CLAUDE.md 的项目结构章节
- 如果变更涉及 `pom.xml` 或依赖声明 → 可能需要更新技术栈说明

#### 第三步：对比现有文档

Claude 会读取当前的相关文档，把文档中记录的内容和 Git 显示的实际代码做对比：
- 文档说"支持 X 功能"但代码里没有 → 文档过时了，删除或修正
- 代码里有 Y 模块但文档没提 → 补充到文档里

#### 第四步：更新文档

最后 Claude 会直接编辑相关文档，写入变更内容。

---

#### 关键结论

所以 Claude Code 做文档同步时，**Git 是事实来源，文档是映射目标**。这意味着：

| 场景 | Claude 怎么做 |
|---|---|
| 想了解这次改了什么 | `git diff` + `git status` |
| 想检查文档是否过时 | 读文档 + 对比代码 |
| 想更新 SPEC.md | 基于 Git 变更内容推断业务影响 |
| 想更新 DATABASE.md | 对比 migration 文件和现有描述 |

这也反过来说明：**文档的价值不在于"记录变更"，而在于"解释现状"。** 因为变更本身已经被 Git 记录了，文档只需要说清楚"当前系统是什么样子的"，不需要和 Git 争当变更记录仪——那是 CHANGELOG 的职责。

#### 一个真实的逻辑缺口：多提交场景

上面的描述有一个隐含假设：每次触发文档同步时，变更范围是清晰的。

但实际开发中，一个新模块往往分多次提交：

```
commit a1b2c3d: 添加 OrderController
commit d4e5f6g: 添加 OrderService
commit h7i8j9k: 添加 OrderRepository + migration
commit l0m1n2o: 添加单元测试
commit p3q4r5s: 修复测试问题
```

这时候如果直接问 CC"检查这次改动并更新文档"，CC 只能看到当前 HEAD 相对于某个基准点的差异。它无法自动判断"这是一个完整功能的五次提交"，而不是"五个零散的改动"。

**Git 本身不感知"功能"**，功能边界是人为赋予的语义。

所以这里需要一个"由人来指定范围"的步骤。

---

#### 解法一：触发时明确指定范围（推荐）

最简单直接的方式，触发文档同步时告诉 CC 看哪里：

```text
请帮我同步文档，基于从 feature/order-create 分支 merge 到 main 之间的所有 commits：
- commits: a1b2c3d, d4e5f6g, h7i8j9k, l0m1n2o, p3q4r5s
- 功能：订单创建完整流程
```

或者更简单的方式：

```text
从上一次文档同步（commit abc123）到现在，所有变更都属于"订单创建"功能，请做一次完整的文档更新。
```

**commit message 在这里非常重要。** 如果团队养成了在 commit message 里写功能名的习惯，CC 可以通过 `git log` 自动汇总同一功能的多次提交。

---

#### 解法二：PR 作为功能单元

更好的做法是把 **PR 作为文档同步的触发单元**，而不是每次单独 commit。

一个 PR 合并时，CC 可以看到：

```bash
git log main..HEAD --oneline   # 这个 PR 里的所有 commits
git diff main...HEAD --name-only  # 这个 PR 改的所有文件
```

PR 天然就是一个"功能完成"的边界。合并者决定合的时候，就是一次文档检查的最好时机。

这也回到了 Q2 里的"合并者负责文档同步"策略——两者是配合的。

---

#### 解法三：定期批量同步，而不是每次功能完成后同步

如果团队节奏不允许每个 PR 都做文档同步，可以改成：

- 每周一次 Claude 文档体检
- 每次发布前统一做一次文档收口

这时 CC 会看：**上一次文档同步点到当前 HEAD 之间所有的 commits。** 你只需要告诉它"上次同步是什么时候"：

```text
上次文档同步是在 4 月 1 日，请基于 4 月 1 日至今的所有 commits，做一次文档更新。
```

这需要你在某个地方记录"上次文档同步的基准点"——可以是最后一次文档同步的 commit hash，或者 CHANGELOG 里的版本日期。

---

#### 关键结论

| 场景 | CC 如何知道看哪些 commits |
|---|---|
| 单次 commit 完成一个功能 | 直接看当前 `git diff` |
| 一个 PR 包含完整功能 | 用 `git log main..HEAD` 看到 PR 内所有 commits |
| 多 commit 手动指定 | 触发时明确列出 commit 范围或起止点 |
| 定期批量同步 | 告诉 CC"上次同步的基准 commit/日期"，CC 自动拉取差异 |

**核心原则：CC 不知道你的"功能"是什么，只知道 commits。你需要告诉它功能的边界在哪里。** 最好的方式不是每次手动列 commit，而是让 PR 成为功能边界，让 commit message 带上功能名，这样 CC 可以自动推断。

这是文档体系在实际推广中最常遇到的阻力。说实话，这不是一个技术问题，而是一个**流程和共识问题**。

### Q2. 团队有人不愿意更新文档怎么办

#### 先承认一个前提

你没有办法强迫每个人都主动写文档。即使强迫，效果也不好——写出来的东西要么敷衍了事，要么和实际代码脱节，更糟糕。

所以正确的思路不是"让每个人都写文档"，而是：

> **把文档维护变成一个不需要文档撰写者亲自动笔的事情。**

#### 解法一：PR 合并者负责文档同步

把"文档是否需要更新"纳入 Code Review 的检查项，但不是检查"作者有没有写文档"，而是：

- 每次 PR 合并时，由 **合并者** 决定是否需要同步文档
- 如果需要，叫 Claude Code 来做这件事
- 作者只需要写好代码和 commit message

这样就不会把文档负担压在不愿意写文档的人身上。

#### 解法二：用 Claude Code 做文档守护者，而不是靠人

如果你真的在意文档质量，更实际的做法是：

**不要依赖人主动更新，而是在关键节点用 Claude 做一次文档扫描。**

例如：
- 每个 Sprint 结束时，叫 Claude 做一次"文档一致性检查"
- 每次发布前，叫 Claude 更新 CHANGELOG 和 SPEC.md
- 每个月做一次"文档体检"

这样即使平时没人更新文档，项目也不会积累大量的文档债务。

#### 解法三：只在文档确实影响协作时才要求更新

对于小型团队或早期项目，可以把文档分成两类：

**关键文档（必须保持准确）：**
- SPEC.md —— 因为它直接影响需求理解和任务对齐
- DEPLOYMENT.md —— 因为它影响其他人的运行环境

**辅助文档（可以容忍过时）：**
- ARCHITECTURE.md
- DATABASE.md（只要 migration 文件准确， DATABASE.md 偶尔过时问题不大）

这样就把"文档维护"的范围缩到最小，只在最影响协作的地方强制同步。

#### 解法四：明确"文档是对自己未来的投资"

对于真的完全不配合的人，可以私下沟通一个事实：

> "你现在不更新文档，下次你休假时别人来接你的需求，要花双倍时间理解你的代码。这个成本最终会回到你自己身上。"

这个逻辑比"文档是团队规范"更有说服力。

#### 总结

| 策略 | 适用场景 | 核心思路 |
|---|---|---|
| 合并者负责文档同步 | 有 Code Review 习惯的团队 | 责任人不等于撰写人 |
| 关键节点 Claude 强制扫描 | 文档质量混乱的团队 | 定期收拾，而不是随时收拾 |
| 只维护关键文档 | 小团队 / 早期项目 | 减少必须维护的范围 |
| 私下沟通文档的投资回报 | 针对个人 | 用利益逻辑而不是规则压力 |

最不推荐的做法是：**定一个规则说"所有人必须更新文档"，然后期望大家自觉执行。** 这在实践中大概率会失败。
