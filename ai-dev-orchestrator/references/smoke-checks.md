# 冒烟检查 API 端点清单

> **配置**：在 `CONFIGURATION.md` 中设置你的项目 API 端点。以下为模板示例。

## 核心 API 清单模板

以下端点用于验证后端各模块是否正常加载。用户应根据自己的项目修改端点。

### 认证模块（无需 token）

| 端点 | 方法 | 期望状态 | 说明 |
|------|------|---------|------|
| `{project.login_endpoint}` | POST | 200 | 正确凭据登录 |
| `{project.login_endpoint}` | POST | 401 | 错误凭据（验证异常处理） |

### 系统管理（需要 token）

| 端点 | 方法 | 期望状态 | 说明 |
|------|------|---------|------|
| `/api/system/users` | GET | 200 | 用户列表 |

### 业务模块（需要 token）

| 端点 | 方法 | 期望状态 | 说明 |
|------|------|---------|------|
| `/api/purchase/orders` | GET | 200 | 采购订单列表 |
| `/api/sales/orders` | GET | 200 | 销售订单列表 |
| `/api/warehouse/warehouses` | GET | 200 | 仓库列表 |

> 根据你实际的业务模块添加或删除端点。每个模块至少保留一个健康检查端点。

## 冒烟检查脚本

```bash
#!/bin/bash
# 冒烟检查 - 验证所有核心模块是否正常

BASE_URL="{project.base_url}"
PASS=0
FAIL=0
TOTAL=0

# 获取 token
LOGIN_RESP=$(curl -s -X POST "$BASE_URL{project.login_endpoint}" \
  -H "Content-Type: application/json" \
  -d '{"username":"{project.test_username}","password":"{project.test_password}"}')

TOKEN=$(echo "$LOGIN_RESP" | grep -o '"token":"[^"]*"' | cut -d'"' -f4)

if [ -z "$TOKEN" ]; then
  echo "无法获取 token，后端可能未正常运行"
  echo "响应: $LOGIN_RESP"
  exit 1
fi

echo "Token 获取成功"
echo ""

AUTH_HEADER="Authorization: Bearer $TOKEN"

# 检查函数
check_api() {
  local name="$1"
  local method="$2"
  local url="$3"
  local expect="$4"

  TOTAL=$((TOTAL + 1))

  code=$(curl -s -o /dev/null -w "%{http_code}" -X "$method" "$url" -H "$AUTH_HEADER")

  if [ "$code" = "$expect" ]; then
    echo "$name -> $code"
    PASS=$((PASS + 1))
  else
    echo "$name -> $code (期望 $expect)"
    FAIL=$((FAIL + 1))
  fi
}

# 执行检查 - 根据你的项目修改以下端点
check_api "System" "GET" "$BASE_URL/api/system/users" "200"
check_api "Purchase" "GET" "$BASE_URL/api/purchase/orders" "200"
check_api "Sales" "GET" "$BASE_URL/api/sales/orders" "200"
check_api "Warehouse" "GET" "$BASE_URL/api/warehouse/warehouses" "200"

echo ""
echo "结果: $PASS/$TOTAL 通过, $FAIL 失败"

if [ $FAIL -gt 0 ]; then
  echo ""
  echo "有 API 未通过冒烟检查"
  echo "可能原因:"
  echo "  - 404: @ComponentScan 未覆盖该模块"
  echo "  - 500: GlobalExceptionHandler 未注册或业务异常"
  echo "  - 401/403: JWT 过滤器或安全配置问题"
  exit 1
fi

echo "全部通过"
exit 0
```

## 异常排查指南

### 404 — 模块未被扫描

**排查步骤**：
1. 读取主应用启动类（如 `YourAdminApplication.java`）
2. 检查 `@ComponentScan(basePackages = {...})` 是否包含返回 404 的模块所在包
3. 如果没有，添加到 basePackages

**常见遗漏**：
- `com.yourcompany.business` — 业务模块
- `com.yourcompany.workflow` — 工作流
- `com.yourcompany.common` — 公共工具（包括 GlobalExceptionHandler）

### 500 — 业务异常

**排查步骤**：
1. 查看后端日志中的异常堆栈
2. 确定是哪个 Service/Controller 抛出的异常
3. 检查是否是因为 Bean 依赖缺失

**常见原因**：
- GlobalExceptionHandler 未被扫描 → 业务异常直接变成 500
- Repository 未被扫描 → JPA 仓库为空
- WebSocket 未配置 → WebSocketService 无法创建

### 401/403 — 认证/授权问题

**排查步骤**：
1. 确认 token 是否正确
2. 检查 SecurityConfig 中该端点是否需要认证
3. 检查 JWT 过滤器是否正常工作
