# AI 开发与测试 Skills

> 面向 AI 辅助开发的轻量级改后验证 skill 体系。

版本: 2.0.0 | 日期: 2026-07-03

## 定位

这个仓库提供 6 个 skill，用来让 AI 在改完代码后完成合适的验证。v2 针对更强的新模型做了重构：入口 skill 保持短小，模型根据真实 diff 和项目脚本选择足够但不过度的验证路径，复杂修复和 E2E 诊断细节放到 references 按需读取。

核心目标不是强迫所有项目跑同一条流水线，而是让 AI：

- 真的证明改动有效；
- 不用硬编码端口、账号、路径和包名；
- 不通过删除/放宽测试来制造绿色；
- 清楚区分本地通过、测试环境通过和线上验证。

## Skill 列表

| Skill | 角色 | 何时使用 |
| --- | --- | --- |
| `ai-dev-orchestrator` | 改后验证主入口 | 代码改动可能需要编译、冒烟、API、浏览器或 E2E 验证 |
| `ai-dev-fix` | 机械性失败修复 | 编译/启动/冒烟/测试失败像是不同步、fixture 过期、扫描遗漏或路径漂移 |
| `ai-test-route` | 风险驱动测试路由 | 不确定该跑多深的测试 |
| `bs-ai-lightweight` | 快速本地冒烟 | 页面/API/登录/单一流程快速确认即可 |
| `bs-ai-standard` | 单功能浏览器测试 | 单个功能需要交互、断言、API 感知、表单或登录态 |
| `bs-ai-e2e` | 发布级流程验证 | 跨页面/跨模块业务流程需要 UI 和运行时证据 |

## 验证契约

`ai-dev-orchestrator` 应该：

1. 先读取真实 diff、项目脚本、CI 配置和现有测试。
2. 按行为风险选择验证深度，而不是套固定流水线。
3. 优先使用仓库已有命令，不优先使用通用示例。
4. 只有机械性不同步时才使用 `ai-dev-fix`。
5. 输出证据：运行了什么命令、结果如何、自动修了哪些文件、跳过了什么、剩余风险是什么、验证是本地还是线上。

## 测试深度

| 风险 | 典型改动 | 最低验证 |
| --- | --- | --- |
| 极小 | 文档、注释、静态文案、孤立样式 | 可不跑运行时检查，或只做定向 UI 冒烟 |
| 低 | 内部重构、Entity/DTO/Service 改动且不改 API contract | 编译/build + 聚焦单测/集成测试 |
| 中 | Controller、API 响应结构、异常处理、鉴权边界、表单行为 | 编译/build + 聚焦测试 + API/浏览器冒烟 |
| 高 | 新模块、跨模块流程、数据库迁移、权限、订单/支付类流程 | 完整 E2E，并采集 network/console 证据 |

## 重要边界

- 不要使用未配置的硬编码路径、端口、账号、包名或接口。
- 不要删除、跳过、放宽测试来换绿色。
- 浏览器流程不能只看页面可见，还要看关键 API/network/console 证据。
- 高风险测试失败后不要降级成轻量测试来掩盖问题。
- 本地 green 不等于测试环境或线上验证。

## 安装

复制目录到对应 agent 的 skills 目录。

Claude Code:

```bash
cp -r ai-dev-orchestrator ~/.claude/skills/
cp -r ai-dev-fix ~/.claude/skills/
cp -r ai-test-route ~/.claude/skills/
cp -r bs-ai-lightweight ~/.claude/skills/
cp -r bs-ai-standard ~/.claude/skills/
cp -r bs-ai-e2e ~/.claude/skills/
```

Codex:

```bash
cp -r ai-dev-orchestrator ~/.codex/skills/
cp -r ai-dev-fix ~/.codex/skills/
cp -r ai-test-route ~/.codex/skills/
cp -r bs-ai-lightweight ~/.codex/skills/
cp -r bs-ai-standard ~/.codex/skills/
cp -r bs-ai-e2e ~/.codex/skills/
```

## 按需参考资料

入口 skill 只保留关键规则，重内容按需读取：

- `ai-dev-fix/references/fix-patterns.md`
- `ai-dev-orchestrator/references/maven-phases.md`
- `ai-dev-orchestrator/references/smoke-checks.md`
- `ai-test-route/references/test-depth-guide.md`
- `bs-ai-e2e/autopsy-matrix.md`
- `bs-ai-e2e/test-report-template.md`

## License

MIT License. See [LICENSE](LICENSE).
