# 常见编译/启动失败自动修复模式

> **配置**：包名和路径为示例，请替换为你项目的实际值。主应用类参见 `CONFIGURATION.md`。

## 模式 1: 实体字段变更 → 测试编译失败

### 症状

```
xxx.java:[45,27] 不兼容的类型: EnumType无法转换为java.lang.String
xxx.java:[72,27] 不兼容的类型: EnumType无法转换为java.lang.String
```

### 原因

Entity 的字段类型从枚举改为了 String（或反之），但对应的测试文件仍使用旧类型。

### 修复步骤

1. 读取 Entity 文件，确认字段类型变更
2. 搜索所有测试文件中对该枚举的引用
3. 逐一替换为新的类型

```bash
# 查找所有使用旧枚举的测试文件
grep -r "Unit\.\(KG\|TON\|LITER\)" --include="*Test.java" {project.backend_path}/
```

### 替换规则

| 旧值 | 新值 |
|------|------|
| `Unit.KG` | `"kg"` |
| `Unit.TON` | `"ton"` |
| `Unit.LITER` | `"liter"` |
| `null` (枚举) | `null` (String，不变) |

---

## 模式 2: Mockito thenReturn 类型歧义

### 症状

```
对thenReturn(T)的引用不明确
  方法 org.mockito.stubbing.OngoingStubbing.thenReturn(Object) 适用于 (int)
  方法 org.mockito.stubbing.OngoingStubbing.thenReturn(Long) 适用于 (int)
```

### 原因

Java 泛型推断在重载方法场景下无法确定返回类型。

### 修复

```java
// 修复前
when(mockService.count()).thenReturn(10);

// 修复后 — 方式1: 显式类型转换
when(mockService.count()).thenReturn((Long) 10L);

// 修复后 — 方式2: 使用 doReturn
doReturn(10L).when(mockService).count();
```

---

## 模式 3: 找不到方法/符号

### 症状

```
xxx.java:[101,22] 找不到符号
  符号:   方法 getProcessDefinitionName()
  位置: 类型为org.flowable.task.api.Task的变量 mockTask
```

### 原因

- 测试中 mock 了不存在的方法
- API 版本升级后方法被移除

### 修复

```java
// 修复前 — 调用了不存在的方法
when(mockTask.getProcessDefinitionName()).thenReturn("审批流程");

// 修复后 — 移除该行（如果测试不依赖此值）
// 或改为调用实际存在的方法
when(mockTask.getProcessDefinitionId()).thenReturn("approval-v1");
```

---

## 模式 4: @ComponentScan 遗漏

### 症状

```
Parameter 0 of constructor in xxxService required a bean of type
'com.yourcompany.business.xxx.repository.XxxRepository' that could not be found.
```

### 修复

在主应用启动类 `{project.main_application_class}` 中添加 @ComponentScan：

```java
@SpringBootApplication
@ComponentScan(basePackages = {
    "com.yourcompany.admin",
    "com.yourcompany.business",      // ← 确保包含此包
    "com.yourcompany.workflow",      // ← 确保包含此包
    "com.yourcompany.common"         // ← 确保包含此包
})
@EntityScan(basePackages = "com.yourcompany")
@EnableJpaRepositories(basePackages = "com.yourcompany")
@EnableJpaAuditing
@EnableAsync
public class YourAdminApplication { ... }
```

---

## 模式 5: WebSocket 可选依赖

### 症状

```
Parameter 2 of constructor in NotifyService required a bean of type
'com.yourcompany.common.websocket.service.WebSocketService' that could not be found.
```

### 修复

**步骤 1**：给 WebSocketService 加条件注解

```java
@Service
@RequiredArgsConstructor
@ConditionalOnBean(SimpMessagingTemplate.class)  // ← 新增
public class WebSocketService {
    private final SimpMessagingTemplate messagingTemplate;
}
```

**步骤 2**：使用方改为可选依赖

```java
@Service
public class NotifyService {
    @Nullable private final WebSocketService webSocketService;

    public NotifyService(
        SysNotifyMessageRepository messageRepository,
        SysNotifyTemplateRepository templateRepository,
        @Nullable WebSocketService webSocketService  // ← @Nullable
    ) {
        this.messageRepository = messageRepository;
        this.templateRepository = templateRepository;
        this.webSocketService = webSocketService;
    }

    // 使用时加 null 检查
    if (webSocketService != null) {
        webSocketService.sendToUser(receiver, "/queue/notify", vo);
    }
}
```

---

## 模式 6: GlobalExceptionHandler 未生效

### 症状

- 业务抛出 BizException，但返回 500 而不是对应的错误码
- 错误响应格式不是 `{"code": 401, "message": "xxx"}`

### 排查

1. 确认 GlobalExceptionHandler 的完整包路径
2. 确认该包在 @ComponentScan 的 basePackages 中
3. 如果不在，添加到 basePackages

### 修复

```java
// 确认 GlobalExceptionHandler 在 com.yourcompany.common.core.exception
// 确保 @ComponentScan 包含 com.yourcompany.common
@ComponentScan(basePackages = {
    "com.yourcompany.admin",
    "com.yourcompany.business",
    "com.yourcompany.workflow",
    "com.yourcompany.common"     // ← 必须包含
})
```

---

## 模式 7: API 路径不匹配

### 症状

E2E 测试请求返回 404，但 Controller 存在。

### 排查

1. 读取 Controller 的 @RequestMapping / @GetMapping 路径
2. 对比测试中的 URL 路径
3. 修正不一致的部分

### 常见不一致

| 测试中的路径 | Controller 实际路径 | 修正 |
|------------|-------------------|------|
| `/api/supplier/suppliers` | `/api/suppliers` | 去掉多余的 `/supplier` |
| `/api/purchase/order` | `/api/purchase/orders` | 复数形式 |
| `/api/auth/system/login` | `/api/auth/login` | 去掉多余路径 |

---

## 模式 8: 依赖版本不匹配

### 症状

```
Could not resolve dependencies for project com.yourcompany:your-admin
  com.yourcompany:your-business:jar:1.0.0 was not found
```

### 修复

1. 先安装被依赖的模块：`mvn install -DskipTests -pl your-business -am`
2. 再安装目标模块：`mvn install -DskipTests -pl your-admin`

---

## 修复后验证

每次修复后，必须执行：

```bash
# 快速验证编译
mvn test-compile -q -f "{project.backend_path}"

# 如果通过，再打包验证
mvn install -DskipTests -pl 受影响模块 -am -f "{project.backend_path}"
```

**不要假设修复一定成功，必须实际编译验证。**
