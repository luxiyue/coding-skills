---
description: 上线前 checklist 检查，基于 git diff 分析 Apollo、DB、MQ、定时任务等变更
argument-hint: "[optional: 目标分支名，默认 release]"
disable-model-invocation: true
allowed-tools: Bash(git:*), Grep, Glob, Read
---

# Pre-Deploy Check

## 执行步骤

### Step 1：获取 Git Diff

```bash
# 解析参数，无参数默认 release
TARGET_BRANCH="${ARGUMENTS:-release}"

# 拉取最新远端
git fetch origin

# 找分叉点
MERGE_BASE=$(git merge-base HEAD origin/${TARGET_BRANCH})

# 变更文件列表
git diff ${MERGE_BASE}...HEAD --name-status

# 完整 diff（仅新增行）
git diff ${MERGE_BASE}...HEAD
```

### Step 2：逐项分析 7 类检查

对 Step 1 获取的完整 diff 内容，依次按以下规则扫描**新增行**（以 `+` 开头，排除 `+++` 文件头）：

---

#### 【检查项 1】Apollo 配置变更

**匹配模式（新增行中）：**
- `@ApolloJsonValue\("\$\{` —— 新增 ApolloJsonValue 注解
- `@Value\("\$\{` —— 新增 @Value 注解
- **排除** key 前缀为以下框架自带配置：`spring.`, `server.`, `logging.`, `management.`, `mybatis.`, `feign.`, `ribbon.`, `hystrix.`

**操作建议：** 无默认值（即注解中不含 `:` 分隔的默认值）的 key 必须提前在 Apollo 配置中心添加对应环境的配置，否则服务启动会报错。

---

#### 【检查项 2】MySQL 表/字段变动

**匹配模式（新增行中）：**
- `@TableName` / `@Table` / `@Entity` —— 新增数据库实体类
- `@TableField` / `@Column` —— 新增字段映射

**匹配模式（变更文件列表中）：**
- 文件名匹配 `*Mapper.xml` —— MyBatis XML 变更
- 文件名匹配 `*DAO.java` / `*Mapper.java` —— DAO 层变更

**操作建议：** 有 DDL/DML 变更时需提前申请 SQL 上线单，并在灰度/生产环境执行 SQL 后再发布服务。

---

#### 【检查项 3】三方接口依赖（调用外部 Feign）

**匹配模式（新增行中）：**
- `@FeignClient` —— 新增 Feign 客户端

**排除规则：** 文件路径中包含 `/api/`、`-api/`、`_api/` 或模块名含 `api`（即属于本项目对外暴露的 API 模块）的文件不计入此项，归入检查项 7。

**操作建议：** 确认下游服务已上线对应接口版本，避免调用不存在的接口导致运行时异常。

---

#### 【检查项 4】MQ 变更（消费者 / 生产者 / Topic）

**匹配模式（新增行中）：**
- `@KafkaListener` —— 新增 Kafka 消费者
- `@OnsMessageListener` —— 新增阿里云 RocketMQ 消费者
- `@RocketMQMessageListener` —— 新增开源 RocketMQ 消费者
- `implements MessageListener` —— 新增 MQ 消息监听器
- `class.*Producer` —— 新增生产者类
- `@Value\("\$\{.*[Tt]opic` —— 新增 Topic 相关配置注入

**操作建议：** 在 MQ 控制台提前创建对应的 Topic 和 ConsumerGroup，并确认订阅关系配置正确。

---

#### 【检查项 5】XJob / 定时任务

**匹配模式（新增行中）：**
- `@ElasticJobConfig` —— 新增 ElasticJob 任务
- `@XxlJob` —— 新增 XXL-Job 任务
- `@Scheduled` —— 新增 Spring 定时任务
- `implements ElasticSimpleJob` —— 新增 ElasticJob 简单任务实现类

**操作建议：** 在对应的任务调度平台（XXL-Job 管理台 / ElasticJob-Cloud）注册新任务，配置 Cron 表达式和执行器，否则任务不会触发。

---

#### 【检查项 6】Groovy 脚本

**匹配模式（变更文件列表中）：**
- 文件后缀 `.groovy` —— 新增或修改 Groovy 脚本文件

**匹配模式（新增行中）：**
- `GroovyShell` / `GroovyClassLoader` / `GroovyScriptEngine` —— 新增 Groovy 动态执行引用

**操作建议：** 需提前在脚本平台（如公司内部脚本管理系统）同步更新脚本内容，动态加载类需确认类路径可达。

---

#### 【检查项 7】对外 Feign 接口（API 模块发布）

**匹配模式：** 文件路径包含 `/api/`、`-api/`、`_api/` 或模块名含 `api` 的文件中，新增行含：
- `@FeignClient` —— 新增对外 Feign 接口定义
- `@RequestMapping` / `@GetMapping` / `@PostMapping` / `@PutMapping` / `@DeleteMapping` —— 新增接口路径
- 新增 `DTO` / `VO` / `Request` / `Response` 类（文件名匹配对应后缀）

**操作建议：** API 模块有变更时需同步发布新版本的 release 包（Maven），下游依赖方更新版本后才能使用新接口。

---

### Step 3：输出 Checklist 报告

按以下 Markdown 格式输出报告，所有检查项均须列出：

```markdown
# 🚀 Pre-Deploy Checklist

> 对比分支：`<当前分支>` → `origin/<目标分支>`
> 分叉点 Commit：`<merge-base hash>`
> 检查时间：`<当前时间>`

---

## 检查结果汇总

| # | 检查项 | 状态 | 涉及文件数 |
|---|--------|------|-----------|
| 1 | Apollo 配置变更 | ⚠️ 需操作 / ✅ 无需操作 | N |
| 2 | MySQL 表/字段变动 | ⚠️ 需操作 / ✅ 无需操作 | N |
| 3 | 三方接口依赖 | ⚠️ 需操作 / ✅ 无需操作 | N |
| 4 | MQ 变更 | ⚠️ 需操作 / ✅ 无需操作 | N |
| 5 | XJob / 定时任务 | ⚠️ 需操作 / ✅ 无需操作 | N |
| 6 | Groovy 脚本 | ⚠️ 需操作 / ✅ 无需操作 | N |
| 7 | 对外 Feign 接口 | ⚠️ 需操作 / ✅ 无需操作 | N |

---

## 详细分析

### 1. Apollo 配置变更

<!-- 若无变更 -->
✅ **无需操作** — 未检测到新增的 Apollo/Value 配置项。

<!-- 若有变更 -->
⚠️ **需要操作** — 检测到以下新增配置 key，请在上线前于 Apollo 配置中心添加：

| 文件 | 配置 Key | 是否有默认值 | 操作建议 |
|------|----------|-------------|---------|
| `com/example/XxxService.java` | `xxx.yyy.enable` | ❌ 无 | 必须提前在 Apollo 配置 |
| `com/example/YyyConfig.java` | `zzz.timeout` | ✅ 有(3000) | 可选配置 |

---

### 2. MySQL 表/字段变动

✅ **无需操作** — 未检测到实体类或 Mapper 变更。

<!-- 或 -->
⚠️ **需要操作** — 检测到以下 DB 相关变更，请提前申请 SQL 上线单：

| 文件 | 变更类型 | 涉及表/字段 | 操作建议 |
|------|---------|------------|---------|
| `XxxEntity.java` | 新增实体类 | `t_xxx` | 申请建表 SQL |
| `YyyMapper.xml` | Mapper 变更 | `t_yyy` | 申请 DML SQL |

---

### 3. 三方接口依赖

✅ **无需操作** — 未检测到新增外部 FeignClient。

<!-- 或 -->
⚠️ **需要操作** — 检测到以下新增 FeignClient，请确认下游服务已上线：

| 文件 | FeignClient 名称 | 操作建议 |
|------|----------------|---------|
| `XxxFeignClient.java` | `xxx-service` | 确认 xxx-service 已上线对应接口 |

---

### 4. MQ 变更

✅ **无需操作** — 未检测到 MQ 相关变更。

<!-- 或 -->
⚠️ **需要操作** — 检测到以下 MQ 变更，请提前在 MQ 控制台创建：

| 文件 | 变更类型 | Topic / Group | 操作建议 |
|------|---------|--------------|---------|
| `XxxConsumer.java` | 新增消费者(@KafkaListener) | `xxx-topic` | 在 Kafka 控制台创建 Topic + ConsumerGroup |

---

### 5. XJob / 定时任务

✅ **无需操作** — 未检测到新增定时任务。

<!-- 或 -->
⚠️ **需要操作** — 检测到以下新增任务，请在调度平台注册：

| 文件 | 注解类型 | 任务标识 | 操作建议 |
|------|---------|---------|---------|
| `XxxJob.java` | `@XxlJob` | `xxxJobHandler` | 在 XXL-Job 管理台注册执行器和任务 |

---

### 6. Groovy 脚本

✅ **无需操作** — 未检测到 Groovy 脚本变更。

<!-- 或 -->
⚠️ **需要操作** — 检测到以下 Groovy 相关变更：

| 文件 | 变更类型 | 操作建议 |
|------|---------|---------|
| `scripts/xxx.groovy` | 新增脚本文件 | 在脚本平台同步上传最新脚本内容 |

---

### 7. 对外 Feign 接口（API 模块）

✅ **无需操作** — API 模块未检测到接口变更。

<!-- 或 -->
⚠️ **需要操作** — API 模块检测到以下变更，需发布新版本 release 包：

| 文件 | 变更类型 | 操作建议 |
|------|---------|---------|
| `api/XxxFeignClient.java` | 新增接口方法 | 发布 Maven release 包，通知下游升级版本 |

---

## ✅ 上线前确认清单

- [ ] Apollo 配置已在目标环境添加（如有）
- [ ] SQL 上线单已审批并执行（如有）
- [ ] 下游 Feign 服务已上线对应接口（如有）
- [ ] MQ Topic/ConsumerGroup 已在控制台创建（如有）
- [ ] 定时任务已在调度平台注册（如有）
- [ ] Groovy 脚本已在脚本平台同步（如有）
- [ ] API 模块 release 包已发布，下游已升级（如有）
```

---

## 注意事项

1. **只分析新增行**：diff 中以 `+` 开头（排除 `+++` 文件头行）的内容才需要关注，删除的代码不产生上线操作。
2. **API 模块识别**：通过文件路径中是否包含 `/api/`、`-api/`、`_api/` 或模块目录名包含 `api` 来区分"对外暴露接口"（检查项 7）和"调用外部服务"（检查项 3）。
3. **@Value 过滤**：排除 `spring.*`、`server.*`、`logging.*`、`management.*`、`mybatis.*`、`feign.*`、`ribbon.*`、`hystrix.*` 等框架内置配置前缀，只关注业务自定义配置。
4. **默认值判断**：`@Value("${key:defaultVal}")` 中含 `:` 说明有默认值，启动时不强依赖 Apollo；`@Value("${key}")` 无默认值，必须提前配置。
5. **通用性保证**：所有匹配规则基于 Java 注解名称和文件后缀，不包含任何项目特有的模块名、类名或包路径。
