# 测试深度选择参考

> **配置**：项目路径和测试运行器参见 `CONFIGURATION.md`。

## 判断规则速查

### 极小（前端冒烟）

**特征**（全部满足）：
- [ ] 只改了前端文件
- [ ] 不涉及业务逻辑
- [ ] 不改 API 调用
- [ ] 不改组件交互

**典型场景**：
- 改 placeholder 文案
- 改按钮文字
- 改颜色/样式
- 修复拼写错误

**验证方式**：
```bash
cd "{project.frontend_path}"
# 直接检查页面加载
npx playwright test --grep "相关模块" --reporter=list
```

---

### 小（bs-ai-lightweight）

**特征**（任一满足即升级）：
- [ ] 改了 Entity 字段类型
- [ ] 改了 Service 内部逻辑
- [ ] 改了 DTO
- [ ] 改动文件数 <= 3
- [ ] 不涉及 Controller
- [ ] 不新增 API

**典型场景**：
- Entity 字段类型变更
- Service 方法内部重构
- DTO 新增/删除字段

**验证方式**：
```
调用 bs-ai-lightweight
- 登录 → 访问受影响页面 → 确认功能正常
- 检查 API 返回 200
- 检查控制台无 JS 错误
```

---

### 中（bs-ai-standard）

**特征**（任一满足即升级）：
- [ ] 改了 Controller
- [ ] 新增/修改了 API 端点
- [ ] 改了异常处理逻辑
- [ ] 改了权限/认证配置
- [ ] 改了 API 响应格式

**典型场景**：
- 新增 API 接口
- 修改 API 请求/响应格式
- 修复错误处理（如 500 → 401）
- 调整权限规则

**验证方式**：
```
调用 bs-ai-standard
- 所有受影响的 API → 正确状态码
- 错误处理 → 正确的错误响应格式
- 权限控制 → 正确的授权行为
- 前端页面加载 + 数据渲染
```

---

### 大（bs-ai-e2e）

**特征**（任一满足即升级）：
- [ ] 新增完整模块
- [ ] 改动文件数 > 3
- [ ] 涉及多个模块
- [ ] 新增完整业务流程
- [ ] 数据库表结构变更

**典型场景**：
- 新增审批模块
- 采购/销售流程重构
- 工作流引擎集成
- 新增报表模块

**验证方式**：
```
调用 bs-ai-e2e
- 完整业务流程端到端验证
- 网络请求层级验证
- 性能指标检查
- 自动故障诊断
```

---

## 快速决策流程图

```
改了什么？
  │
  ├─ 纯前端文案/样式 → 极小 → 前端冒烟
  │
  ├─ Entity/Service/DTO 小改动 → 检查:
  │   ├─ 改了 Controller? → 是 → 中
  │   ├─ 改了 API? → 是 → 中
  │   └─ 其他 → 小
  │
  ├─ Controller 改动 → 中
  │
  └─ 新增模块/多模块重构 → 大
```

---

## 外部测试技能调用说明

> 以下技能为外部依赖，需单独安装。参见 `CONFIGURATION.md`。

### bs-ai-lightweight

```
适用: 快速冒烟，验证页面功能基本正常
命令: /bs-ai-lightweight 或 /bs-quick
耗时: 3-5 分钟
```

### bs-ai-standard

```
适用: 标准测试，验证 API + 前端功能
命令: /bs-ai-standard
耗时: 5-10 分钟
```

### bs-ai-e2e

```
适用: 深度 E2E，验证完整业务流程
命令: /bs-ai-e2e 或 /full-e2e
耗时: 10-20 分钟
```

**注意**：bs-ai-e2e 需要 Playwright MCP + Chrome DevTools MCP 双服务运行。如果 MCP 未配置，降级到使用 Playwright CLI 的 E2E 测试（`npx playwright test`）。
