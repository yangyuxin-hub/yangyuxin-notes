# 动手练习：构建你的 Research Agent

## 练习目标

基于 1.5 节的 ReAct 代码，将它改造成一个**你自己的 Research Agent**，连接到真实工具链。

## 练习分级

### 基础级（必做）

**目标**：让 agent 能搜索真实网页

将练习代码中的 `execute_tool` 函数连接到真实 API：

1. 注册 [SerpAPI](https://serpapi.com) 或 [Tavily](https://tavily.com) 获取免费 API Key
2. 替换 `web_search` 函数：

```python
import requests

def web_search(query: str) -> str:
    # 以 Tavily 为例
    api_key = "YOUR_TAVILY_API_KEY"
    response = requests.post(
        "https://api.tavily.com/search",
        json={"api_key": api_key, "query": query, "max_results": 5},
    )
    data = response.json()
    results = [f"{r['title']}: {r['url']}" for r in data.get("results", [])]
    return "\n".join(results)
```

**交付物**：一个能搜索真实网页并返回结构化结果的 Agent。

---

### 进阶级（建议做）

**目标**：加上**记忆层**，让 Agent 能跨轮次记住之前的信息

添加向量存储（可以用 `chromadb` 或 `FAISS`）：

```python
import chromadb

chroma_client = chromadb.Client()
collection = chroma_client.create_collection("research_memory")

def add_to_memory(text: str, metadata: dict):
    # 将重要发现存入向量数据库
    embedding = get_embedding(text)  # 用 embedding API
    collection.add(
        embeddings=[embedding],
        documents=[text],
        metadatas=[metadata],
        ids=[str(uuid.uuid4())]
    )

def recall(query: str, top_k: int = 3):
    # 检索相关记忆
    query_embedding = get_embedding(query)
    results = collection.query(
        query_embeddings=[query_embedding],
        n_results=top_k
    )
    return results["documents"][0]
```

**交付物**：一个能记住之前研究发现的 Agent。

---

### 挑战级（选做）

**目标**：把 Research Agent 接到你的 arXiv Pipeline，变成**自动化学术研究助手**

整体架构：
```
用户输入研究主题
       ↓
Research Agent（ReAct + 真实搜索）
       ↓
arXiv 论文检索 + 摘要生成
       ↓
关键信息提取（关键图表、数据、结论）
       ↓
自动发布到微信公众号/小红书
```

**交付物**：一个给定研究主题后，能自动完成"搜索 → 读论文 → 写摘要 → 发布"的完整 pipeline。

---

## 参考解决方案

> 练习完成后，可以对比 [我的 arXiv Pipeline 项目](https://github.com/yangyuxin-hub) 查看完整实现。

## 提交你的成果

完成任意一级后：
1. 把代码整理成 GitHub 仓库
2. 写一个 README 说明你做了什么
3. 在 [学习日记](../learning-log/) 中记录你的实现过程和遇到的问题

---

**返回**：[Chapter 1 · Deep Research](../README.md)
