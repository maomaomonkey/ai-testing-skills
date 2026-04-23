# Maven 编译/打包各阶段参考

> **配置**：项目路径请在 `CONFIGURATION.md` 中设置。示例中的路径为占位符，请替换为你的实际路径。

## 常用命令

### 编译阶段

```bash
# 仅编译主代码（不编译测试）
mvn compile -q

# 编译测试代码（也会编译主代码）
mvn test-compile -q

# 清理 + 编译
mvn clean compile -q
```

### 打包阶段

```bash
# 安装到本地仓库（跳过测试）
mvn install -DskipTests -q

# 安装指定模块及其依赖
mvn install -DskipTests -pl 模块名 -am

# 清理 + 安装全部
mvn clean install -DskipTests
```

## 模块依赖关系模板

```
your-project (parent)
├── your-common          ← 公共模块（异常处理、工具类）
├── your-business        ← 业务模块（依赖 common）
│   ├── purchase/        ← 采购
│   ├── sales/           ← 销售
│   └── warehouse/       ← 仓储
├── your-admin           ← 主应用（依赖 common + business）
└── your-workflow        ← 工作流（依赖 common）
```

## 按改动类型选择编译范围

| 改了什么 | 编译命令 |
|---------|---------|
| 只改了 common 模块 | `mvn install -DskipTests -pl your-common` |
| 改了 common + admin | `mvn install -DskipTests -pl your-common,your-admin -am` |
| 改了 business 模块 | `mvn install -DskipTests -pl your-business -am` |
| 改了多个模块 | `mvn clean install -DskipTests` |
| 不确定 | `mvn test-compile -q`（最快验证编译是否通过） |

## 启动后端

```bash
cd "{project.backend_path}/{project.admin_module}"
mvn spring-boot:run
```

**注意**：在 Git Bash 环境下 Maven 可能不可用。如果 `mvn` 命令找不到，需要用户在 Windows CMD 执行。

## 检查后端是否就绪

```bash
# 健康检查（轮询，最多等待 60 秒）
for i in $(seq 1 12); do
  code=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:8080{project.login_endpoint} \
    -X POST -H "Content-Type: application/json" \
    -d '{"username":"admin","password":"admin123"}' 2>/dev/null)
  if [ "$code" = "200" ]; then
    echo "后端已就绪，HTTP $code"
    break
  fi
  sleep 5
done
```

## 停止后端

```bash
# Windows CMD（从 bash 无法直接执行）
taskkill /F /IM java.exe

# Linux/Mac
pkill -f "spring-boot:run"
```

**注意**：在 Git Bash 中 `taskkill` 不可用。需要用户在 Windows CMD 手动停止，或通过其他方式终止 Java 进程。
