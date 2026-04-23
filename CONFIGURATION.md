# 配置指南 / Configuration Guide

> 本系统专为 Spring Boot + Maven 多模块项目设计。首次使用前，请按以下步骤配置。

---

## 中文：首次使用配置

### 1. 安装 Skill 文件

将以下目录复制到你的 Claude Code skills 目录（`~/.claude/skills/`）：

```
ai-dev-orchestrator/    →  主编排器
ai-dev-fix/             →  自动修复引擎
ai-test-route/          →  测试路由器
```

### 2. 配置项目路径

在使用本系统前，请明确以下路径信息。AI 会在执行时读取你的实际路径：

| 配置项 | 说明 | 你的值 |
|--------|------|--------|
| `project.backend_path` | 后端项目根目录 | `/path/to/project/backend` |
| `project.admin_module` | 主应用模块名 | `your-admin-module` |
| `project.frontend_path` | 前端项目根目录 | `/path/to/project/frontend` |
| `project.main_application_class` | Spring Boot 主启动类 | `YourAdminApplication.java` |
| `project.base_url` | 后端 API 地址 | `http://localhost:8080` |
| `project.login_endpoint` | 登录接口 | `/api/auth/login` |
| `project.test_username` | 测试账号用户名 | `admin` |
| `project.test_password` | 测试账号密码 | `admin123` |

### 3. 配置冒烟 API 端点

在 `ai-dev-orchestrator/references/smoke-checks.md` 中，将示例端点替换为你项目的实际端点。每个业务模块至少保留一个健康检查端点。

### 4. 配置组件扫描包路径

如果你的项目不是 `com.yourcompany.*` 包结构，请在以下文件中替换为你的实际包名：
- `ai-dev-fix/SKILL.md` — Pattern 3 示例
- `ai-dev-fix/references/fix-patterns.md` — Pattern 4/5/6 示例
- `ai-dev-orchestrator/references/smoke-checks.md` — 异常排查指南

### 5. 前置检查

- [ ] Maven 已安装且可在 shell 中运行（`mvn --version`）
- [ ] 数据库已启动（冒烟检查需要）
- [ ] 后端可以正常启动（`mvn spring-boot:run`）
- [ ] （可选）`bs-ai-lightweight`、`bs-ai-standard`、`bs-ai-e2e` 测试技能已安装

### 6. 验证配置

完成配置后，让 AI 修改任意代码，然后输入 `/开发编排` 或 `/dev-orchestrate`，确认全流程正常执行。

---

## English: First-Time Setup

### 1. Install Skill Files

Copy these directories to your Claude Code skills directory (`~/.claude/skills/`):

```
ai-dev-orchestrator/    →  Main orchestrator
ai-dev-fix/             →  Auto-fix engine
ai-test-route/          →  Test router
```

### 2. Configure Project Paths

Before using the system, define the following. The AI will read these during execution:

| Config Item | Description | Your Value |
|-------------|-------------|------------|
| `project.backend_path` | Backend project root | `/path/to/project/backend` |
| `project.admin_module` | Admin module name | `your-admin-module` |
| `project.frontend_path` | Frontend project root | `/path/to/project/frontend` |
| `project.main_application_class` | Spring Boot main class | `YourAdminApplication.java` |
| `project.base_url` | Backend API URL | `http://localhost:8080` |
| `project.login_endpoint` | Login endpoint | `/api/auth/login` |
| `project.test_username` | Test account username | `admin` |
| `project.test_password` | Test account password | `admin123` |

### 3. Configure Smoke API Endpoints

In `ai-dev-orchestrator/references/smoke-checks.md`, replace example endpoints with your actual endpoints. Each business module should have at least one health-check endpoint.

### 4. Configure Component Scan Packages

If your project doesn't use `com.yourcompany.*` packages, update these files:
- `ai-dev-fix/SKILL.md` — Pattern 3 example
- `ai-dev-fix/references/fix-patterns.md` — Patterns 4/5/6 examples
- `ai-dev-orchestrator/references/smoke-checks.md` — Troubleshooting guide

### 5. Prerequisites

- [ ] Maven installed and available (`mvn --version`)
- [ ] Database running (required for smoke checks)
- [ ] Backend starts normally (`mvn spring-boot:run`)
- [ ] (Optional) `bs-ai-lightweight`, `bs-ai-standard`, `bs-ai-e2e` skills installed

### 6. Verify Configuration

After setup, have the AI modify any code, then run `/dev-orchestrate` to verify the full pipeline works.

---

## 非 Spring Boot 项目适配 / Non-Spring-Boot Adaptation

### 中文

本系统默认面向 Spring Boot + Maven 多模块项目。如需适配其他技术栈：

- **Gradle 项目**：将 `mvn test-compile` 替换为 `gradle testClasses`，`mvn install` 替换为 `gradle publishToMavenLocal`
- **Node.js 项目**：将 Maven 命令替换为 `npm run build` 或 `npm test`
- **非 Java 项目**：需重写 ai-dev-fix 的修复模式（目前仅支持 Java 编译错误解析）

### English

This system targets Spring Boot + Maven multi-module projects by default. To adapt for other stacks:

- **Gradle projects**: Replace `mvn test-compile` with `gradle testClasses`, `mvn install` with `gradle publishToMavenLocal`
- **Node.js projects**: Replace Maven commands with `npm run build` or `npm test`
- **Non-Java projects**: Rewrite ai-dev-fix repair patterns (currently only parses Java compilation errors)

---

## 外部技能依赖 / External Skill Dependencies

| 技能 | 必需/可选 | 用途 |
|------|-----------|------|
| `bs-ai-lightweight` | 可选 | 轻量冒烟测试 |
| `bs-ai-standard` | 可选 | 标准 API + 前端测试 |
| `bs-ai-e2e` | 可选 | 深度 E2E 测试（需 Playwright MCP） |

> 即使未安装这些外部技能，编排器仍可正常执行 Phase 1-4（影响分析、自动修复、编译验证、冒烟检查），仅跳过 Phase 5（智能测试）。

---

## 故障排查 / Troubleshooting

### Maven 命令找不到

**原因**：Git Bash 环境下可能没有 Maven。

**解决**：
- 如果后端已在运行（curl 能通），跳过编译，直接冒烟
- 需要编译时，在 Windows CMD / macOS Terminal 执行 `mvn` 命令

### 后端无法自动重启

**原因**：bash 无 `taskkill` 命令。

**解决**：按编排器输出的提示手动重启。

### 冒烟检查全部 404

**原因**：@ComponentScan 未覆盖业务模块。

**解决**：按 ai-dev-fix 的 Pattern 4 修复启动类的包扫描配置。
