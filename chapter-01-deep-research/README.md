# Chapter 1 · Deep Research 原理与实现

> 从零理解自主研究 Agent 的五大阶段

## 本章目标

学完这章后，你能：
- 理解 Deep Research 五阶段模型
- 掌握 ReAct 循环的原理与代码实现
- 对比四种架构（Monolithic / Pipeline / Multi-Agent / Hybrid）并理解选型逻辑
- 自己动手构建一个 Research Agent

## 内容安排

1. [什么是 Deep Research](./1.1-什么是Deep-Research.md) — 概念澄清与本质理解
2. [五个核心阶段](./1.2-五个核心阶段.md) — 澄清 → 分解 → 迭代 → 解析 → 综合
3. [ReAct 循环原理](./1.3-ReAct循环原理.md) — Plan → Act → Observe 循环机制
4. [四种架构对比](./1.4-四种架构对比.md) — Monolithic / Pipeline / Multi-Agent / Hybrid
5. [Python 实战：ReAct 实现](./1.5-Python-ReAct实战.md) — 从零实现可用的 Research Agent
6. [动手练习](./exercises/1-exercise-build-research-agent.md) — 构建你自己的 Research Agent

## 关联项目

- [FounderMind](https://github.com/yangyuxin-hub) — 多角色 Agent 协调实战
- [arXiv Auto-Publish Pipeline](https://github.com/yangyuxin-hub) — CDP + LLM + Research Agent 实战

## 前置知识

- Python 基础
- 对 LLM API 调用有基本了解（Anthropic / OpenAI）
- 了解 Function Calling 概念

## 来源

- 本章内容基于 [Claude Deep Research 学习卡片](https://claude.ai/share/ed9ddb17-6f68-4d8a-b1b0-f06ff04f308a) 整理
- 参考：[PromptLayer - Deep Research](https://promptlayer.com)、[Microsoft Research Critique Architecture](https://microsoft.com)
