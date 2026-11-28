---
title: RAG 核心：向量化与检索
tags:
  - LangChain
  - RAG
  - Embedding
  - 向量库
  - Milvus
categories:
  - Python
  - LangChain
date: 2026-11-24 20:00:00
---

# 一、向量化（Embedding）

### 1.1 什么是向量化

向量化（Embedding）把**文本转换成一个高维数值向量**。语义相近的文本，向量在空间中距离也近——这就是「相似度检索」的数学基础。

```
"我爱上班"  → [0.0092, -0.0474, 0.0499, ...]   # 1024 维浮点向量
"我爱工作"  → [0.0085, -0.0451, 0.0502, ...]   # 与上一句语义接近，向量也接近
"拒绝加班"  → [-0.0310, 0.0182, -0.0267, ...]  # 语义不同，向量差异大
```

向量化由**专门的 Embedding 模型**完成，与对话模型（Chat Model）是两种不同的模型。

### 1.2 OllamaEmbeddings（本地向量模型）

用本地 Ollama 跑的向量模型，免费、可离线（摘自练习代码 `day07/06.向量化-Ollama.ipynb`）：

```python
from langchain_ollama import OllamaEmbeddings

# 1. 创建 Embedding 模型
embeddings = OllamaEmbeddings(
    model="qwen3-embedding:0.6b",   # 向量模型名
    dimensions=1024                  # 向量维度
)

# 2. 向量化单条文本（查询用）
vector = embeddings.embed_query("我爱上班")
print(len(vector))                   # 1024

# 3. 批量向量化（文档用）
texts = ["我要躺平", "我爱工作", "拒绝加班"]
vectors = embeddings.embed_documents(texts)
print(len(vectors), len(vectors[0])) # 3 条, 维度 1024
```

两个方法的区别：

- **`embed_query(text)`**：向量化单个查询（用户问题）。
- **`embed_documents(texts)`**：批量向量化文档（知识片段）。

> 两个方法内部可能用不同的处理逻辑（如查询加前缀、文档不加），所以查询和文档请分别调用对应方法。

### 1.3 DashScopeEmbeddings（阿里云向量模型）

云端向量模型，效果更好、无需本地部署（摘自练习代码 `day07/07.向量化-阿里云.ipynb`）：

```python
from langchain_community.embeddings import DashScopeEmbeddings

embeddings = DashScopeEmbeddings(
    model="text-embedding-v4",      # 阿里云百炼的向量模型
)
# 自动从 .env 读取 DASHSCOPE_API_KEY

vector = embeddings.embed_query("我爱上班")
vectors = embeddings.embed_documents(["我要躺平", "我爱工作", "拒绝加班"])
```

> 注意：`DashScopeEmbeddings` 来自 `langchain_community`，该包正在被废弃（会有 DeprecationWarning）。生产环境建议迁到独立集成包，但现阶段仍可用。

### 1.4 衡量相似度：余弦相似度

两个向量「有多像」常用**余弦相似度**衡量，取值范围 [-1, 1]，越接近 1 越相似（摘自练习代码）：

```python
import numpy as np

def cosine_similarity(vec1, vec2):
    dot = np.dot(vec1, vec2)
    return dot / (np.linalg.norm(vec1) * np.linalg.norm(vec2))

# 比较 "我爱上班" 与其他句子的相似度
for i, v in enumerate(vectors):
    print(f"{texts[i]}: {cosine_similarity(vector, v):.3f}")
# 我要躺平: 0.415
# 我爱工作: 0.873   ← 最相似
# 拒绝加班: 0.424
```

「我爱上班」和「我爱工作」相似度最高（0.873），印证了「语义相近 → 向量相近」。

---

# 二、VectorStore 向量库

向量库负责**存储文档向量，并按相似度检索**。LangChain 用统一的接口抽象，`InMemoryVectorStore` 是最简单的内存实现。

### 2.1 创建与入库

```python
from langchain_ollama import OllamaEmbeddings
from langchain_core.vectorstores import InMemoryVectorStore

# 1. 初始化向量模型
embeddings = OllamaEmbeddings(model="qwen3-embedding:0.6b", dimensions=1024)

# 2. 初始化 VectorStore（绑定向量模型）
vector_store = InMemoryVectorStore(embeddings)

# 3. 添加文档（自动完成向量化再存储）
ids = vector_store.add_documents(documents)

# 4. 删除文档
vector_store.delete(["doc_1"])
```

`add_documents` 会自动调用 `embed_documents` 完成向量化，然后把「向量 + 原文 + metadata」一起存起来。

### 2.2 相似度检索

```python
# 不带分数：返回 list[Document]
result = vector_store.similarity_search(query="论语中教育的目的是什么", k=2)

# 带分数：返回 list[(Document, score)]
result = vector_store.similarity_search_with_score(query="论语中教育的目的是什么", k=2)
for doc, score in result:
    print(doc.id, score)        # doc_3: 0.723（分数越低/越高取决于实现，这里数值越大越相关）
```

- `k`：返回前 k 个最相关的片段。
- `similarity_search` 返回 Document；`similarity_search_with_score` 额外返回相关度分数。

### 2.3 检索 + 生成（手动串联）

把检索到的片段拼进提示词，交给模型生成答案（摘自练习代码 `day07/08.VectorStore.ipynb` 的在线阶段）：

```python
query = "论语中教育的目的是什么？"

# 1. 检索
docs = vector_store.similarity_search(query)
context = "\n".join(doc.page_content for doc in docs)

# 2. 拼接提示词
prompt = f"""
你是一个教资考试专家，需要根据提供的上下文回答问题，不能编造答案。
context: ```{context}```
query: ```{query}```
"""

# 3. 调用模型生成答案
response = chat_model.invoke(prompt)
print(response.content)
# 教育目的：以完善人格为教育的首要目的，培养士和君子。
```

这就是 RAG 最朴素的形式，第 7 篇会升级成 Agent 自动完成检索。

---

# 三、Milvus 向量数据库

内存版 VectorStore 重启即丢，生产环境用**专门的向量数据库**。**Milvus** 是最主流的开源向量数据库，支持海量向量存储、索引、混合检索。

### 3.1 初始化 Milvus（含混合检索）

```python
from langchain_milvus import Milvus, BM25BuiltInFunction

vectorstore = Milvus(
    embeddings,                                # 向量模型（稠密向量）
    collection_name="langchain_collection",    # collection 名称
    builtin_function=BM25BuiltInFunction(      # 生成稀疏向量（BM25 关键词检索）
        analyzer_params={"type": "chinese"}    # 中文分词
    ),
    vector_field=["dense", "sparse"],          # 向量字段：稠密 + 稀疏
    connection_args={"uri": settings.rag.milvus_url},  # Milvus 地址
    drop_old=True,                             # 是否删旧 collection
)
```

关键概念：

- **稠密向量（dense）**：Embedding 模型生成的语义向量，做「语义检索」。
- **稀疏向量（sparse）**：BM25 生成的关键词向量，做「关键词检索」。
- **混合检索（hybrid search）**：同时用稠密 + 稀疏两种向量检索，再融合排序，兼顾语义和关键词，召回效果最好。

### 3.2 入库与删除

```python
vectorstore.add_documents(docs)               # 入库，返回主键 id 列表
vectorstore.delete([470771708278081466])      # 按 id 删除
```

### 3.3 混合检索：加权融合（weighted）

```python
result = vectorstore.similarity_search_with_score(
    query="给教师的建议是谁写的",
    ranker_type="weighted",                   # 加权融合
    ranker_params={"weights": [0.4, 0.6]}     # [语义, 关键词] 的权重
)
```

`weights=[0.4, 0.6]` 表示最终分数 = 0.4 × 语义分 + 0.6 × 关键词分。

### 3.4 混合检索：RRF（Reciprocal Rank Fusion）

```python
result = vectorstore.similarity_search_with_score(
    query="给教师的建议是谁写的",
    ranker_type="rrf",                        # 倒数排名融合
    ranker_params={"k": 60}
)
```

RRF 按「排名」而非「分数」融合，更稳健，是混合检索的常用默认。

### 3.5 元数据过滤（expr）

利用切分时存入 metadata 的标题层级，可以**按条件过滤**（只检索某章节）：

```python
result = vectorstore.similarity_search_with_score(
    query="给教师的建议是谁写的",
    ranker_type="rrf",
    ranker_params={"k": 60},
    expr="h3 like '%代表人物%'"               # 只检索 H3 标题含「代表人物」的块
)
```

### 3.6 Cross-Encoder 重排（Rerank）

混合检索后，还可用**重排模型（Cross-Encoder）**对结果做精排，进一步提升准确率（摘自练习代码 `day08/02`，使用阿里云 `gte-rerank-v2`）：

```python
from pymilvus import Function, FunctionType

def create_cross_encoder_ranker(queries):
    return Function(
        name="dashscope_semantic_ranker",
        input_field_names=["text"],
        function_type=FunctionType.RERANK,
        params={
            "reranker": "model",
            "provider": "ali",
            "model_name": "gte-rerank-v2",
            "queries": queries,
        },
    )

result = vectorstore.similarity_search_with_score(
    query,
    reranker=create_cross_encoder_ranker([query]),
)
```

> Cross-Encoder 会把「查询 + 文档」成对输入模型算精确相关度，比向量余弦相似度更准，但更慢，通常用于「先粗召回、再精排」的第二阶段。

---

# 小结

本篇是 RAG 的第二环——**把片段变向量、存进向量库、按相似度检索**：

1. **向量化**：`embed_query`（查询）/ `embed_documents`（文档）；`OllamaEmbeddings` 本地免费、`DashScopeEmbeddings` 云端；相似度用余弦相似度衡量。
2. **VectorStore**：`InMemoryVectorStore` 内存版（测试用）；`add_documents` 入库、`similarity_search` / `similarity_search_with_score` 检索。
3. **Milvus**：生产级向量库，支持「稠密 + 稀疏」**混合检索**（`weighted` 加权 / `rrf` 倒数排名）、`expr` 元数据过滤、Cross-Encoder 重排。

> 本篇示例摘自练习代码 `hm-insurance/agent-service/notebooks/day07/06.向量化-Ollama.ipynb`、`07.向量化-阿里云.ipynb`、`08.VectorStore.ipynb`、`day08/02.LangChain-Milvus.ipynb`。
