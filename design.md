# AI 开发编排系统设计文档

> **注意**：本文档为中文设计笔记。英文文档见 `README.md`。

**日期**: 2026-04-17
**作者**: AI 开发编排 Skill 设计
**状态**: 实现中

---

## 问题陈述

在鸿硕ERP 2.0 开发过程中，存在严重的人工返工循环：

1. **AI 改完代码不编译** → 重启后发现编译失败
2. **改了A忘了改B** → 实体改了测试没同步，install 阶段才报错
3. **组件扫描遗漏** → 新模块 Controller/Repository 没被扫描，API 全部 404
4. **改了源码没重新安装** → 运行的是旧 JAR，Bug 没修
5. **E2E 测的是壳不是芯** → 页面可见=通过，API 404 了照样通过

每次出问题需要：用户手动重启 → 看报错 → 贴给 AI → 改 → 再重启 → 循环 5-6 轮。

## 解决方案

三层 Skill 架构，AI 全自动化处理，人只看结果：

| Skill | 角色 | 触发方式 |
|-------|------|---------|
| `ai-dev-orchestrator` | 主入口，编排全流程 | `/dev-orchestrate` 或 `开发编排` |
| `ai-dev-fix` | 内部调用，自动修复编译/启动错误 | 编排器自动调用 |
| `ai-test-route` | 内部调用，智能选择测试深度 | 编排器自动调用 |

## 工作流程

```
ai-dev-orchestrator
  ├─ Layer 0: 影响分析（分析改动，判断需要同步改什么）
  ├─ Layer 1: ai-dev-fix 自动修复（编译错误、测试不同步）
  ├─ Layer 2: 编译验证（mvn test-compile + install）
  ├─ Layer 3: 冒烟验证（启动后端 + curl 检查核心 API）
  ├─ Layer 4: ai-test-route 选择并执行测试（lightweight/standard/e2e）
  └─ 输出报告
```

## 设计原则

1. **AI 做所有机械工作**：编译、修复、重启、检查全自动化
2. **人只做决策**：看报告、决定是否提交
3. **问题发现越早越好**：编译阶段发现问题比启动后发现成本低 10 倍
4. **目标驱动**：成功标准明确 = 编译通过 + 冒烟通过 + 测试通过

## 与 Karpathy 原则的对齐

| Karpathy 原则 | 体现 |
|-------------|------|
| Think Before Coding | Layer 0 先分析影响范围 |
| Simplicity First | 只验证必要层级 |
| Surgical Changes | 修复只改受影响文件 |
| Goal-Driven Execution | 成功标准明确 |
