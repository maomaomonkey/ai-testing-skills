---
name: ai-dev-fix
description: AI 开发自动修复。被 ai-dev-orchestrator 内部调用，专门分析编译错误、启动失败、测试不同步等问题并自动修复。不直接由用户触发。
triggers: []
version: 1.1.0
---

# AI 开发修复器（ai-dev-fix）

## 定位

被 `ai-dev-orchestrator` 内部调用的**自动修复引擎**。专注于：
1. 分析编译错误并修复
2. 分析启动失败原因并修复
3. 分析测试不同步并修复

**不直接由用户触发**，只在编排器的 Phase 2 和错误重试时自动调用。

---

## 修复模式库

### 模式 1: 实体字段变更导致测试编译失败

**症状**：
```
xxx.java:[45,27] 不兼容的类型: Unit无法转换为java.lang.String
```

**修复步骤**：
1. 读取实体类，确认字段类型变更
2. 搜索所有测试文件中对该字段的引用
3. 将旧类型替换为新类型：
   - 枚举值 `Unit.KG` → 字符串 `"kg"`
   - 枚举值 `Unit.TON` → 字符串 `"ton"`
4. 重新编译验证

**示例**：
```java
// 修复前
@Test
void testInventory() {
    Inventory inv = new Inventory();
    inv.setUnit(Unit.KG);  // 旧：枚举
}

// 修复后
@Test
void testInventory() {
    Inventory inv = new Inventory();
    inv.setUnit("kg");     // 新：字符串
}
```

### 模式 2: Mockito 方法调用歧义

**症状**：
```
对thenReturn(T)的引用不明确
  方法 org.mockito.stubbing.OngoingStubbing.thenReturn(Object) 适用于 ()
```

**修复步骤**：
1. 读取方法签名，确认返回类型
2. 在 mock 调用中添加类型转换：`thenReturn((具体类型) value)`
3. 或使用 `doReturn(value).when(mock).方法()`

**示例**：
```java
// 修复前
when(mockService.count()).thenReturn(10);

// 修复后
when(mockService.count()).thenReturn((Long) 10L);
```

### 模式 3: @ComponentScan 遗漏导致 Bean 找不到

**症状**：
```
Parameter 0 of constructor in xxxService required a bean of type
'com.yourcompany.business.xxx.repository.XxxRepository' that could not be found.
```

**修复步骤**：
1. 读取主应用启动类（如 `{project.main_application_class}`），检查当前 @ComponentScan 范围
2. 读取找不到的 Bean 所在的包路径
3. 在 @ComponentScan 的 basePackages 中添加遗漏的包
4. 同样检查 @EnableJpaRepositories 和 @EntityScan

**示例**：
```java
// 修复前
@SpringBootApplication
@EntityScan(basePackages = "com.yourcompany")
@EnableJpaAuditing
public class YourAdminApplication { ... }

// 修复后
@SpringBootApplication
@ComponentScan(basePackages = {"com.yourcompany.admin", "com.yourcompany.business",
    "com.yourcompany.workflow", "com.yourcompany.common"})
@EntityScan(basePackages = "com.yourcompany")
@EnableJpaAuditing
public class YourAdminApplication { ... }
```

### 模式 4: WebSocket/可选依赖导致 Bean 找不到

**症状**：
```
Parameter 2 of constructor in xxxService required a bean of type
'com.yourcompany.common.websocket.service.WebSocketService' that could not be found.
```

**修复步骤**：
1. 在依赖类上加 `@ConditionalOnBean(依赖的类型.class)`
2. 在构造函数中将依赖标记为 `@Nullable`
3. 在使用处加 null 检查

**示例**：
```java
// WebSocketService 加上条件注解
@Service
@ConditionalOnBean(SimpMessagingTemplate.class)
public class WebSocketService { ... }

// 构造函数改为可选
@Nullable private final WebSocketService webSocketService;

public NotifyService(..., @Nullable WebSocketService webSocketService) {
    this.webSocketService = webSocketService;
}

// 使用时加 null 检查
if (webSocketService != null) {
    webSocketService.sendToUser(...);
}
```

### 模式 5: GlobalExceptionHandler 未被扫描

**症状**：
- 业务抛出 BizException，但返回 500 而不是对应的错误码
- 错误响应格式不符合预期

**修复步骤**：
1. 确认 GlobalExceptionHandler 的包路径
2. 确认该包在 @ComponentScan 范围内
3. 如果不在，添加到 basePackages

### 模式 6: 方法签名变更导致调用方编译失败

**症状**：
```
xxx.java:[96,27] 找不到符号
  符号:   方法 getProcessDefinitionName()
  位置: 类型为org.flowable.task.api.Task的变量 mockTask
```

**修复步骤**：
1. 读取方法签名变更，确认哪些方法被移除或改名
2. 搜索所有调用方
3. 移除对不存在方法的调用，或更新为新方法名

### 模式 7: API 路径不匹配

**症状**：
- E2E 测试请求返回 404，但 Controller 路径正确
- 测试路径与实际路径不一致

**修复步骤**：
1. 读取 Controller 的 @RequestMapping / @GetMapping 路径
2. 对比 E2E 测试中使用的 URL
3. 修正测试中的路径

**示例**：
```typescript
// 修复前
const response = await request.get(`${API_URL}/api/supplier/suppliers`);

// 修复后（Controller 实际路径是 /api/suppliers）
const response = await request.get(`${API_URL}/api/suppliers`);
```

---

## 自动修复流程

```
输入: 编译错误 / 启动失败 / 测试失败信息
  │
  ▼
1. 解析错误信息
  - 编译错误: 从 mvn 输出中提取文件路径、行号、错误描述
  - 启动失败: 从 Spring Boot 日志中提取 Description 和 Action
  - 测试失败: 从测试报告中提取断言失败信息
  │
  ▼
2. 匹配修复模式
  - 遍历修复模式库，找到匹配的修复策略
  - 如果没有匹配的模式 → 标记"需人工介入"
  │
  ▼
3. 执行修复
  - 读取目标文件
  - 执行修改（Edit tool）
  │
  ▼
4. 验证修复
  - 重新编译或重启
  - 如果仍然失败 → 回到步骤 1
  - 最多重试 3 次
  │
  ▼
5. 输出修复报告
  - 修复了哪些文件
  - 改了什么
  - 是否成功
```

---

## 调用方式

本 skill 被 `ai-dev-orchestrator` 通过以下方式调用：

```
在编排器的 Phase 2:
  "调用 ai-dev-fix 修复以下问题: [问题列表]"

在编译/冒烟失败的重试中:
  "编译失败，调用 ai-dev-fix 分析并修复: [错误日志]"
```

---

## 安全边界

- **只修编译/启动相关的问题**，不改动业务逻辑
- **不新增功能**，只修复因不同步导致的失败
- **修复 3 次仍失败** → 停止自动修复，输出详细错误信息让用户手动处理
- **每次修复后必须验证**，不假设修复一定成功
