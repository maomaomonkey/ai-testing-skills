---
name: ai-test-route
description: AI 测试路由。根据改动范围智能选择测试深度（轻量冒烟/标准测试/深度E2E），并调用对应的 bs-ai-* 测试技能。被 ai-dev-orchestrator 内部调用。
triggers: []
version: 1.1.0
---

# AI 测试路由器（ai-test-route）

## 定位

被 `ai-dev-orchestrator` 内部调用的**测试深度选择器**。根据改动范围自动选择最合适的测试深度，避免"小改动跑大测试"或"大改动跑小测试"。

**不直接由用户触发**，只在编排器的 Phase 5 自动调用。

> **外部依赖**：本 skill 会调用 `bs-ai-lightweight`、`bs-ai-standard`、`bs-ai-e2e` 等外部测试技能。这些技能需要单独安装，参见 `CONFIGURATION.md`。如果未安装，编排器将跳过测试阶段并输出警告。

---

## 决策逻辑

### 输入

来自 `ai-dev-orchestrator` Phase 1 的影响分析报告：

```json
{
  "changedFiles": ["Inventory.java", "InventoryDTO.java"],
  "changeTypes": ["entity.field_type"],
  "affectedModules": ["your-business-module"],
  "apiChanges": false,
  "newFeatures": false,
  "scope": "small"
}
```

### 决策矩阵

| 改动范围 | 特征 | 测试深度 | 选择技能 | 预计耗时 |
|---------|------|---------|---------|---------|
| **极小** | 纯前端文案/样式，不改逻辑 | 前端冒烟 | 直接检查 DOM | 30秒 |
| **小** | 单个 Entity/Service 改动，不改 API 行为 | 轻量冒烟 | bs-ai-lightweight | 3-5分钟 |
| **中** | Controller 改动、API 行为变化、新增接口 | 标准测试 | bs-ai-standard | 5-10分钟 |
| **大** | 新增模块、多模块重构、新增业务流程 | 深度 E2E | bs-ai-e2e | 10-20分钟 |

### 判断规则

```
if 只改了前端 HTML/CSS/文案:
  → 极小，直接前端冒烟

else if 改动数量 <= 3 个文件
  and 不涉及 Controller
  and 不新增 API 端点
  and 不新增模块:
  → 小，bs-ai-lightweight

else if 涉及 Controller 改动
  or 新增/修改了 API 端点
  or 改了业务逻辑影响 API 响应:
  → 中，bs-ai-standard

else if 新增完整模块
  or 多模块重构 (>3 个文件)
  or 新增业务流程:
  → 大，bs-ai-e2e
```

---

## 各测试深度说明

### 极小：前端冒烟

**场景**：改了 placeholder 文案、按钮文字、颜色等。

**执行**：
```
1. 访问相关页面
2. 检查修改的元素是否存在且正确
3. 确认页面没有 JS 报错
```

**示例命令**：
```bash
cd "{project.frontend_path}"
npx playwright test --grep "用户管理" --reporter=list
```

### 小：轻量冒烟（bs-ai-lightweight）

**场景**：改了实体字段、修了 Service 内部逻辑、改了 DTO。

**执行**：
- 调用 `bs-ai-lightweight` skill
- 验证：登录 → 访问受影响页面 → 确认功能正常
- 检查：API 端点返回 200
- 检查：控制台无 JS 错误

**关键检查点**：
```
1. POST /api/auth/login → 200 + token
2. 访问受影响的模块页面 → 200
3. 执行一个简单操作（如搜索）→ 确认有数据返回
```

### 中：标准测试（bs-ai-standard）

**场景**：改了 Controller、新增/修改 API、改了异常处理、改了权限逻辑。

**执行**：
- 调用 `bs-ai-standard` skill
- 验证：
  - 所有受影响的 API 端点 → 正确状态码
  - 错误处理 → 正确的错误响应格式
  - 权限控制 → 正确的授权行为
- 检查：
  - 网络请求无 5xx
  - 控制台无错误

**关键检查点**：
```
1. 登录 API → 200 + token
2. 错误登录 → 401（验证异常处理）
3. 受影响的业务 API → 200
4. 错误场景 → 正确的错误码
5. 前端页面加载 + 数据渲染
```

### 大：深度 E2E（bs-ai-e2e）

**场景**：新增模块、多模块重构、新增完整业务流程。

**执行**：
- 调用 `bs-ai-e2e` skill
- 验证完整业务流程：
  - 端到端用户操作流
  - 所有 API 层级验证（Playwright MCP + DevTools MCP）
  - 性能指标检查
  - 自动故障诊断（Phase 4）

**关键检查点**：
```
1. 完整业务流程（如采购→入库→销售→出库）
2. 每个步骤的网络请求验证
3. 控制台无错误/警告
4. 性能指标正常
5. 状态一致性（前端数据与后端一致）
```

---

## 调用方式

本 skill 被 `ai-dev-orchestrator` 通过以下方式调用：

```
在编排器的 Phase 5:
  "调用 ai-test-route，影响分析报告如下: [报告内容]"

ai-test-route 的输出:
  - 选择的测试深度
  - 执行的测试命令
  - 测试结果（通过/失败）
```

---

## 输出格式

```
🧪 测试路由决策
  改动分析: Inventory unit 字段从 Enum 改为 String
  改动文件数: 2
  涉及 Controller: 否
  新增 API: 否
  新增模块: 否
  影响范围: 小

  选择: bs-ai-lightweight（轻量冒烟）
  理由: 只改了 Entity 字段类型，不涉及 API 行为变化

  执行测试...
  结果: ✅ 3/3 通过
```

---

## 安全边界

- **不创建新测试**：只执行已有测试，或在 ai-dev-fix 修复测试不同步后运行
- **不修改测试逻辑**：测试的路径断言、业务断言不因"跑不过"而被弱化
- **测试结果如实报告**：不因为"只改了一行"就假设测试一定通过
- **E2E 失败不降级**：如果 bs-ai-e2e 失败，不自动降级到 bs-ai-lightweight 重新跑（会掩盖真实问题）
