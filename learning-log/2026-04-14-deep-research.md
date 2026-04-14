# 2026-04-14 · Deep Research 架构对比

## 今日学习

### Deep Research 五阶段

澄清任务 → 任务分解 → 迭代搜索 → 多格式解析 → 带引用输出

这五阶段其实是所有信息获取任务的通用框架，不只是 Deep Research 可以用。

### 四种架构

- **Monolithic**：快速验证用，所有逻辑塞进一个 prompt
- **Pipeline**：流程固定后可复用，适合生产环境
- **Multi-Agent**：复杂任务并行探索，质量最高
- **Hybrid**：生成+评审双循环，事实准确性最好

Gemini 是 Monolithic + Pipeline 色彩，Claude 是 Multi-Agent，MS Critique 是 Hybrid。

## 思考与疑问

**Q：什么场景下 Multi-Agent 反而不如 Pipeline？**

当任务简单且流程固定时，Multi-Agent 的协调开销是浪费。更关键的是：Multi-Agent 的错误更难追踪，因为不知道是哪个 Agent 出了问题。

**Q：Reflection 是不是总是比没有好？**

不一定。Reflection 需要额外的 LLM 调用，成本翻倍。如果任务简单（查个天气），直接回答比 Reflection 后再回答效率高太多。Reflection 的价值在高风险、高复杂任务中才体现。

## 实战应用

arXiv Pipeline 可以改造：
- 当前：CDP 爬虫 → LLM 摘要 → 发布（单 Pipeline）
- 改进：Research Agent（Multi-Agent）→ arXiv 搜索 Agent + 摘要 Agent + 核查 Agent → 发布
- 思考：要不要加 Reflection？论文摘要错了问题不大，但如果是投研分析就需要

## 来源

- [Claude 对话：Deep Research 学习卡片](https://claude.ai/share/ed9ddb17-6f68-4d8a-b1b0-f06ff04f308a)
- [MS Researcher Critique Architecture](https://microsoft.com)
