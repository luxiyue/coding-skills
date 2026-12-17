# Java 后端编码约定（coding-spec 必读）

> 本文件定位：被 `/techspec` skill 生成的 `coding-spec.md` 强制引用，作为 AI 编码阶段的**架构铁律**。
> 写代码前必须通读一次，写代码时必须遵守；如确需违反，必须在 coding-spec.md 中显式说明原因。

---

## 1. 包结构与分层

### 1.1 标准包结构
```
src/main/java/{group}/{module}/
├── controller/     # HTTP 入口
├── service/        # 业务编排
│   └── impl/       # Service 实现类
├── dal/            # 数据访问层
│   ├── dao/        # DAO 接口
│   ├── mapper/     # MyBatis Mapper
│   └── po/         # 数据库映射对象
├── domain/         # 领域模型
│   ├── dto/        # 入参对象
│   ├── vo/         # 出参对象
│   ├── bo/         # 业务对象（如需）
│   └── enums/      # 枚举
├── converter/      # 对象转换（MapStruct）
├── config/         # 配置类
├── common/         # 通用工具、常量、异常
│   ├── exception/
│   ├── constant/
│   └── util/
└── infra/          # 基础设施（缓存、MQ、RPC 客户端）
```

### 1.2 分层职责铁律
| 层 | 能做 | 禁止 |
|----|------|------|
| Controller | 参数校验、DTO↔VO 转换、调用 Service | 写业务逻辑、直接调 DAL、捕获业务异常 |
| Service | 业务编排、事务管理、调用 DAL/RPC/MQ | 处理 HTTP 细节、返回 DTO/VO |
| DAL | 纯 CRUD、SQL 执行 | 业务判断、调用其他 Service |

### 1.3 调用方向
- 只允许 `Controller → Service → DAL`
- 禁止反向调用（DAL 调 Service、Service 调 Controller）
- 同层之间：Service 之间可互相调用，但要警惕循环依赖

---

## 2. 异常体系

### 2.1 异常分类
```java
// 业务异常（用户可见、可恢复）
public class BizException extends RuntimeException {
    private final String code;     // 错误码，如 "USER_NOT_FOUND"
    private final String message;  // 用户可见消息
}

// 系统异常（不应发生、需要告警）
public class SystemException extends RuntimeException { ... }
```

### 2.2 异常处理铁律
- Service 抛 `BizException`，不要 try-catch 后 return null
- Controller **不写 try-catch**，由 `@RestControllerAdvice` 统一处理
- 全局异常处理器必须：记录日志、转换为标准响应体、保留 traceId
- 禁止 `catch (Exception e)` 后吞掉，必须至少 `log.error` 或重新抛出

### 2.3 异常码规范
- 命名：`{模块}_{场景}`，如 `USER_NOT_FOUND`、`ORDER_STATE_INVALID`
- 集中定义在枚举类 `ErrorCode`，禁止字符串散落

---

## 3. 事务边界

### 3.1 基本原则
- `@Transactional` **只加在 Service 方法**，不加 Controller、不加 DAO
- 显式声明 `rollbackFor = Exception.class`，避免默认只回滚 RuntimeException
- 事务方法必须 public，避免 private 方法上的 `@Transactional` 失效

### 3.2 事务内禁止
- ❌ 发 MQ 消息（事务回滚后消息已发出）
- ❌ 调用远程服务（RPC/HTTP），延长事务时间
- ❌ 长循环、批量操作（建议拆分到事务外或用 ApplicationEventPublisher）
- ❌ 调用本类的其他 `@Transactional` 方法（代理失效）

### 3.3 事务后操作
事务提交后再执行的操作（发 MQ、刷缓存）：
```java
TransactionSynchronizationManager.registerSynchronization(
    new TransactionSynchronization() {
        @Override
        public void afterCommit() {
            mqProducer.send(...);
        }
    }
);
```

---

## 4. 日志规范

### 4.1 日志级别
| 级别 | 何时使用 |
|------|---------|
| ERROR | 异常 + 完整堆栈 + 上下文参数，必须告警 |
| WARN | 业务降级、重试、可疑数据 |
| INFO | 关键路径入口/出口、外部调用、状态变更 |
| DEBUG | 详细参数、中间结果（生产关闭） |

### 4.2 必打日志
- 接口入参、出参（脱敏后）
- 调用外部服务（RPC/HTTP）的前后 + 耗时
- 抛出异常时（在最外层 catch）
- 关键状态变更（订单状态、用户状态）

### 4.3 日志铁律
- 用占位符 `{}`，禁止字符串拼接：`log.info("user {}", id)` ✅，`log.info("user " + id)` ❌
- 异常日志必须传递异常对象：`log.error("xxx", e)`，不能 `log.error(e.getMessage())`
- 用 MDC 透传 traceId，确保一次请求的所有日志可串联
- 敏感字段（手机号、身份证、密码、token）必须脱敏

---

## 5. 命名约定

### 5.1 对象类型后缀
| 后缀 | 含义 | 示例 |
|------|------|------|
| `Req` / `Query` | Controller 入参 DTO | `CreateUserReq`、`UserListQuery` |
| `VO` / `Resp` | Controller 出参 | `UserVO`、`OrderDetailResp` |
| `BO` | Service 内部业务对象 | `UserBO` |
| `PO` | 数据库映射对象 | `UserPO` |
| `Converter` | 对象转换器 | `UserConverter` |

### 5.2 类命名
- Controller：`{Resource}Controller`，如 `UserController`
- Service 接口：`{Resource}Service`，实现：`{Resource}ServiceImpl`
- DAO：`{Resource}DAO`，Mapper：`{Resource}Mapper`
- 异常：`{业务}Exception`，如 `OrderStateException`

### 5.3 方法命名
- 查询：`getXxx`（单条）、`listXxx`（列表）、`pageXxx`（分页）、`countXxx`、`existsXxx`
- 写入：`createXxx`、`updateXxx`、`deleteXxx`、`batchXxx`
- 校验：`checkXxx`（无返回，失败抛异常）、`validateXxx`
- 转换：`xxxToYyy`、`convertXxx`

---

## 6. 空值与校验

### 6.1 入参校验
- Controller DTO 必须用 `@Valid` + JSR-303 注解（`@NotNull`、`@NotBlank`、`@Min`、`@Size`）
- 校验失败由全局 `MethodArgumentNotValidException` 处理器统一处理
- Service 入口对关键参数二次校验（多入口场景）

### 6.2 返回值规范
- Service 返回**单对象**：用 `Optional<T>` 或抛 `BizException`，**禁止裸返回 null**
- Service 返回**集合**：永远返回 `Collections.emptyList()`，**禁止返回 null**
- Map 返回：`Collections.emptyMap()`

### 6.3 NPE 防御
- 链式调用前判空，或用 `Optional.ofNullable(...).map(...).orElse(...)`
- 集合操作前用 `CollectionUtils.isEmpty()` / `isNotEmpty()`
- 字符串判空用 `StringUtils.isBlank()` / `isNotBlank()`

---

## 7. 缓存规范

### 7.1 Key 命名
- 格式：`{业务前缀}:{维度}:{id}`，如 `user:profile:10086`
- 集中定义 key 模板：`CacheKeys.USER_PROFILE = "user:profile:%s"`
- 禁止散落硬编码的 key 字符串

### 7.2 过期策略
- **所有 key 必须设置过期时间**，禁止永久 key
- 时间设置：分散过期（base + 随机抖动）避免雪崩
- 推荐：`baseTTL + ThreadLocalRandom.nextInt(300)` 秒

### 7.3 三大问题防护
- **穿透**（查不存在的数据）：null 值短期缓存（30s~60s），或布隆过滤器
- **击穿**（热点 key 过期瞬间）：分布式锁 + 双检；或后台异步刷新
- **雪崩**（大批 key 同时过期）：过期时间加随机抖动

### 7.4 缓存与 DB 一致性
- 写场景：**先更新 DB，再删除缓存**（Cache-Aside）
- 不用"先删缓存再写 DB"（并发读会写回旧值）
- 重要数据失效用消息补偿

---

## 8. 工具类约定

| 用途 | 推荐 | 禁用 |
|------|------|------|
| JSON 序列化 | Jackson | fastjson、Gson |
| 集合操作 | JDK Stream + Guava Collections | Hutool |
| 字符串 | commons-lang3 `StringUtils` | 自己写 if-null |
| 时间 | `java.time.*`（LocalDateTime） | `java.util.Date`、`Calendar` |
| HTTP 客户端 | OkHttp / RestTemplate | HttpURLConnection |
| 加密 | commons-codec、JDK 自带 | 自实现 |
| 日志 | SLF4J + Logback | log4j 直接调用 |
| 测试断言 | AssertJ | JUnit `assertEquals`（可读性差） |

---

## 9. 单元测试规范

### 9.1 命名
- 方法名格式：`methodName_condition_expectedResult`
- 示例：`getById_userExists_returnsUserVO`、`createUser_duplicateMobile_throwsBizException`

### 9.2 结构（AAA 模式）
```java
@Test
void createUser_validInput_returnsUserId() {
    // Arrange
    CreateUserReq req = new CreateUserReq("13800138000", "Alice");
    when(userDAO.insert(any())).thenReturn(1);

    // Act
    Long id = userService.create(req);

    // Assert
    assertThat(id).isNotNull();
    verify(userDAO).insert(argThat(po -> "Alice".equals(po.getName())));
}
```

### 9.3 铁律
- 一个测试**只验证一个契约**，不要在一个 @Test 里塞多个场景
- 外部依赖（DAO、RPC、MQ、Redis）**必须 mock**
- 用 `@DisplayName` 描述测试场景（中文可读）
- 测试间不依赖执行顺序、不共享可变状态
- 每个核心 Service 方法对应的所有 UT 契约都必须有对应测试

---

## 10. 禁用清单（硬性红线）

写代码时**任何情况下都不能**出现以下情形。Review 时一旦发现，直接拒绝合并。

### 10.1 依赖注入
- ❌ `@Autowired` 字段注入（用构造器注入 + `final`）
- ❌ `new XxxService()` 直接 new 一个 Spring Bean

### 10.2 分层
- ❌ Controller 写业务逻辑（超过 5 行就值得怀疑）
- ❌ Service 调 Controller、DAL 调 Service
- ❌ Controller 直接调 DAL（跳过 Service）

### 10.3 数据访问
- ❌ 业务代码里写 SQL 字符串拼接（必须走 Mapper）
- ❌ 在循环里查 DB（N+1）
- ❌ 不带 limit 的全表查询

### 10.4 异常
- ❌ `catch (Exception e) {}` 空捕获
- ❌ `catch (Exception e) { return null; }` 吞异常返回 null
- ❌ Controller 写 try-catch（应让全局异常处理器接管）

### 10.5 日志
- ❌ `System.out.println` / `System.err.println`
- ❌ `e.printStackTrace()`
- ❌ 字符串拼接打日志：`log.info("xxx" + obj)`
- ❌ 敏感数据未脱敏直接打印

### 10.6 代码质量
- ❌ 魔法值（数字、字符串直接写在代码里，必须抽常量或枚举）
- ❌ 单方法超过 80 行
- ❌ 单类超过 500 行
- ❌ 单方法圈复杂度超过 10
- ❌ 注释掉的死代码（要删就删，要留写清理由）

### 10.7 事务
- ❌ `@Transactional` 加在 private 方法（代理失效）
- ❌ 事务内发 MQ、调 RPC、长循环
- ❌ 本类方法调用自己的 `@Transactional` 方法

### 10.8 工具类
- ❌ 使用 `Date` / `Calendar`（用 `LocalDateTime`）
- ❌ 使用 `fastjson`（用 Jackson）
- ❌ 使用 `Hutool`（用 Guava + commons-lang3）

---

## 附：本约定的适用边界

- **强约束**：本约定列出的"铁律"和"禁用清单"，AI 编码必须严格遵守，违反必须显式说明
- **弱约束**：风格类约定（命名、注释）允许跟随既有代码风格
- **可演进**：本文件应随团队实践持续更新；如发现新的反模式或更好实践，应回填到这里
