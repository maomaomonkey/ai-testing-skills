---
name: ai-dev-orchestrator
description: AI 开发全流程编排。在代码修改完成后自动触发，串联影响分析、自动修复、编译验证、冒烟检查和智能测试。适用于 Spring Boot 多模块项目的日常开发，实现"AI 写完自动验证，人只看结果"的工作流。
triggers:
  - /dev-orchestrate
  - /开发编排
  - 开发完成后验证
  - 一键验证
  - 全流程验证
version: 1.1.0
---

# AI 开发编排器（ai-dev-orchestrator）

## 定位

开发全流程的**唯一入口**。在 AI 完成代码修改后自动触发，串联以下环节：

1. **影响分析** — 改了什么？需要同步改什么？
2. **自动修复** — 编译错误、测试不同步，AI 自动修
3. **编译验证** — mvn test-compile + mvn install
4. **冒烟验证** — 启动后端 + 核心 API 检查
5. **智能测试** — 根据改动范围选择测试深度
6. **生成报告** — Dev 反馈卡片 + 详细报告

**对外只暴露一个命令**，用户不需要知道内部调了什么 skill、跑了几层。

---

## 何时使用

**必须使用**（写完代码后）：
- 修改了实体类（Entity），需要验证测试是否同步
- 新增或修改了 Controller/Service/Repository
- 改了配置文件（pom.xml、application.yml）
- 修改了前端组件，需要确认前端正常
- 不确定改动是否需要重新编译或打包

**可以跳过**：
- 只改了注释、格式化、空白行
- 明确只改了前端样式文案，不涉及逻辑

---

## 核心工作流

### Phase 1: 影响分析（Layer 0）

**目标**：在编译之前，先搞清楚改了什么、需要同步改什么。

**执行步骤**：

1. **扫描最近的改动**：读取 git diff 或检查最近修改的文件
2. **分类影响范围**：

| 改动类型 | 需要同步检查 | 验证方式 |
|---------|------------|---------|
| Entity 改了 | 对应 Test 是否需要同步 | 检查测试中的类型引用 |
| Controller 改了 | E2E 测试路径是否匹配 | 检查 @RequestMapping 路径 |
| Service 改了 | Service Test 是否需要同步 | 检查方法签名 |
| Repository 改了 | JPA 配置、@EnableJpaRepositories | 检查包扫描范围 |
| pom.xml 改了 | 可能需要重新安装依赖模块 | 全量 install |
| @ComponentScan 改了 | 确认覆盖所有业务模块 | 扫描所有包路径 |

3. **输出分析报告**：

```
📋 影响分析
  检测到改动:
    - Inventory.java (entity) — unit 字段从 Enum 改为 String
  
  需要修复:
    ❌ InventoryTest.java — 第 45、72 行仍使用枚举类型
  
  影响范围评估: 小（只改了字段类型）
```

### Phase 2: 自动修复（调用 ai-dev-fix）

**目标**：在编译之前，把能预判的问题先修掉。

**执行**：
- 调用内部 skill `ai-dev-fix`
- ai-dev-fix 根据 Phase 1 的分析报告，自动修复：
  - 同步测试文件的类型引用
  - 修复 import 语句
  - 修正方法签名
  - 修复 @ComponentScan 覆盖范围（如果有遗漏）

**重试机制**：
- 最多自动修复 3 次
- 3 次后仍失败 → 标记"需人工介入"，跳过后续步骤

### Phase 3: 编译验证（Layer 1 + Layer 2）

**目标**：确保代码能编译、能打包。

**Layer 1 — 编译验证**：
```bash
cd "{project.backend_path}"
mvn test-compile -q
```

> 路径配置见 `CONFIGURATION.md`。

- 如果失败 → 调用 ai-dev-fix 分析编译错误 → 自动修复 → 重试
- 最多重试 3 次
- 通过 → 进入 Layer 2

**Layer 2 — 打包验证**：
```bash
cd "{project.backend_path}"
# 根据 Phase 1 的影响分析，只打包受影响的模块
mvn install -DskipTests -pl 受影响模块 -am
```

- 如果失败 → 调用 ai-dev-fix 分析原因 → 修复 → 重试
- 通过 → 进入 Phase 4

### Phase 4: 冒烟验证（Layer 3）

**目标**：确保后端能启动、核心 API 能通。

**前置检查**：
```bash
# 检查后端是否在 8080 端口运行
curl -s -o /dev/null -w "%{http_code}" http://localhost:8080/api/auth/login \
  -X POST -H "Content-Type: application/json" -d '{"username":"admin","password":"admin123"}'
```

**如果后端未运行**：
1. 尝试启动后端（需要用户在 Windows CMD 执行，因为 bash 环境可能没有 Maven）
2. 等待后端就绪（轮询健康检查，最多 60 秒）

**核心 API 冒烟检查**：

```bash
# 1. 登录获取 token
TOKEN=$(curl -s -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin123"}' | grep -o '"token":"[^"]*"' | cut -d'"' -f4)

# 2. 核心模块检查
curl -s -o /dev/null -w "System: %{http_code}\n" \
  -H "Authorization: Bearer $TOKEN" http://localhost:8080/api/system/users

curl -s -o /dev/null -w "Purchase: %{http_code}\n" \
  -H "Authorization: Bearer $TOKEN" http://localhost:8080/api/purchase/orders

curl -s -o /dev/null -w "Sales: %{http_code}\n" \
  -H "Authorization: Bearer $TOKEN" http://localhost:8080/api/sales/orders

curl -s -o /dev/null -w "Warehouse: %{http_code}\n" \
  -H "Authorization: Bearer $TOKEN" http://localhost:8080/api/warehouse/warehouses

curl -s -o /dev/null -w "Workflow: %{http_code}\n" \
  -H "Authorization: Bearer $TOKEN" http://localhost:8080/api/workflow/tasks
```

**异常处理**：

| 状态码 | 根因 | 自动修复动作 |
|-------|------|------------|
| 404 | 组件扫描遗漏 | AI 检查 @ComponentScan → 修复 → 重启 → 重试 |
| 500 | 全局异常处理器未注册 | AI 检查包扫描范围 → 修复 → 重启 → 重试 |
| 401 | JWT 配置问题 | AI 检查 SecurityConfig → 修复 → 重试 |
| 连接拒绝 | 后端未启动 | 提示用户启动后端 |

**任何模块返回非预期状态码**：
- 调用 ai-dev-fix 诊断问题
- 修复后重启后端
- 重新跑冒烟检查
- 最多重试 3 次

### Phase 5: 智能测试路由（调用 ai-test-route）

**目标**：根据改动范围，自动选择测试深度。

**决策逻辑**：

| 改动范围 | 测试深度 | 选择技能 | 预计耗时 |
|---------|---------|---------|---------|
| 纯前端文案/样式 | 前端冒烟（检查元素可见） | 直接检查 | 30秒 |
| 单个 Entity/Service 小改动 | 轻量冒烟 | bs-ai-lightweight | 3-5分钟 |
| Controller 改动、API 行为变化 | 标准测试 | bs-ai-standard | 5-10分钟 |
| 新增模块、多模块重构 | 深度 E2E | bs-ai-e2e | 10-20分钟 |

**调用**：将 Phase 1 的影响分析报告传给 `ai-test-route`，由其选择并执行对应深度的测试。

### Phase 6: 生成报告

**Dev 反馈卡片**（始终输出到对话）：

```
✅ 开发验证完成 | 2026-04-17 14:30
────────────────────────────────
改动: Inventory unit 字段从 Enum 改为 String
影响范围: 小
  影响分析: ✅ 完成
  自动修复: ✅ 修复 2 个测试文件
  编译验证: ✅ 通过
  打包验证: ✅ 通过
  冒烟检查: ✅ 6/6 API 通过
  测试: ✅ 3/3 通过 (bs-ai-lightweight)
────────────────────────────────
总耗时: 2 分 15 秒
用户可以: 直接提交 / 继续开发
```

**失败时的报告**：

```
❌ 开发验证未完成 | 2026-04-17 14:30
────────────────────────────────
  影响分析: ✅ 完成
  自动修复: ❌ 3 次修复后仍失败
  编译错误: PurchaseOrderServiceTest.java:96 找不到符号 getProcessDefinitionName()
  建议: 请手动检查测试文件与实体类的类型匹配
────────────────────────────────
需要人工介入
```

---

## 常见场景处理

### 场景 A：改了实体类，测试不同步

```
输入: "把 Inventory 的 unit 字段从枚举改为 String"
AI 完成修改 → 自动触发编排器 →

Phase 1: 检测到 Inventory.java 改了 → 检查 InventoryTest.java → 发现枚举引用
Phase 2: ai-dev-fix 同步修改测试文件中的枚举为字符串
Phase 3: mvn test-compile → 通过
Phase 4: 冒烟检查 → 通过
Phase 5: 选择 bs-ai-lightweight → 通过
Phase 6: 生成报告 ✅
```

### 场景 B：新增模块，组件扫描遗漏

```
输入: "新增采购审批模块"
AI 完成修改 → 自动触发编排器 →

Phase 1: 检测到新增 Controller/Service/Repository → 检查 @ComponentScan
Phase 2: ai-dev-fix 确认扫描范围覆盖新模块包路径
Phase 3: mvn install → 通过
Phase 4: 冒烟检查新 API → 200 通过
Phase 5: 选择 bs-ai-e2e（新增模块）→ 通过
Phase 6: 生成报告 ✅
```

### 场景 C：改了代码没重新编译

```
输入: "修复错误密码登录返回 500 的问题"
AI 完成修改 → 自动触发编排器 →

Phase 1: 检测到 GlobalExceptionHandler.java 改了 → 在 common 模块
Phase 2: ai-dev-fix 确认修改正确
Phase 3: mvn install -pl {your_common_module},{your_admin_module} → 更新依赖
Phase 4: 检测到运行中的是旧版本 → 提示重启 → 冒烟验证错误密码返回 401 → 通过
Phase 5: 选择 bs-ai-standard（改了异常处理）→ 通过
Phase 6: 生成报告 ✅
```

---

## 调用关系

```
用户 /dev-orchestrate
       │
       ▼
  ai-dev-orchestrator（本 skill）
       │
       ├── Phase 1: 影响分析（本 skill 内执行）
       ├── Phase 2: 调用 ai-dev-fix → 分析并自动修复
       ├── Phase 3: 编译验证（本 skill 内执行）
       ├── Phase 4: 冒烟验证（本 skill 内执行）
       └── Phase 5: 调用 ai-test-route → 选择并执行测试
```

## 注意事项

1. **Maven 路径**：Windows 环境下 bash 可能没有 Maven。如果 curl 冒烟检查能通，说明后端已在运行，跳过启动步骤。如果不能通，需要提示用户在 Windows CMD 手动启动。
2. **后端重启**：Skill 无法执行 `taskkill`（bash 无此命令）。如果检测到运行中的后端是旧版本，输出明确的提示让用户手动重启。
3. **数据库依赖**：冒烟检查需要数据库运行。如果数据库未启动，冒烟会失败，输出明确的提示。
4. **超时控制**：整个流程控制在 15 分钟内。单个步骤超时（如编译超过 3 分钟）视为失败。
