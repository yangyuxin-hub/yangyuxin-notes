# Chapter 2 · Agentic Loop 核心机制

> 从 ReAct 到完整 Agent 循环：理解 Agent 的"大脑"

## 本章目标

学完这章后，你能：
- 理解 Agentic Loop 的完整闭环（Goal → Plan → Act → Observe → Reflect → Terminate）
- 掌握终止条件的多种判断方式
- 实现带自我反思能力的 Agent 循环
- 理解 Agent "跑飞"的原因并学会加护栏

## 内容安排

1. [什么是 Agentic Loop](./2.1-Agentic-Loop概念.md) — 超越 ReAct 的完整循环
2. [五种循环模式对比](./2.2-循环模式对比.md) — ReAct / Plan-and-Execute / Reflexion / CoT / Tree-of-Thought
3. [终止条件设计](./2.3-终止条件设计.md) — 怎么让 Agent 知道"够了"
4. [Agent 护栏与安全保障](./2.4-Agent护栏与安全.md) — 防止 Agent 跑飞、循环、信息泄露
5. [实战：构建带反思的 Agent](./exercises/2-exercise-agent-with-reflection.md)

## 来源

本章内容基于 Claude 对话 [Agentic loop 概念解释](https://claude.ai/share/...) 和 [Agent 面试知识体系整理](https://claude.ai/share/...) 整理。
