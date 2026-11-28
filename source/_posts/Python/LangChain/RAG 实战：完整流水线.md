---
title: RAG 实战：完整流水线
tags:
  - LangChain
  - RAG
  - Agent
  - 父子块
  - 流水线
categories:
  - Python
  - LangChain
date: 2026-11-26 20:00:00
---

# 一、RAG 的两种实现方式

前面两篇拆解了 RAG 的各个环节，实际落地有两种组织方式：

1. **手动拼接**：自己写「检索 → 拼提示词 → 调模型」的代码（第 6 篇 2.3 已示范）。简单直接，但检索时机固定。
2. **Agentic RAG（智能体 RAG）**：把「检索」封装成**工具**交给 Agent，让模型**自己决定什么时候检索、检索什么**。更灵活，是生产主流。

本篇重点讲 **Agentic RAG**，以及你项目里完整的生产级流水线。

---

# 二、Agentic RAG（RAG Agent）

把向量库检索封装成一个 `@tool`，交给 Agent（摘自练习代码 `day07/09.RAG Agent.ipynb`）。

### 2.1 完整代码

```python
from langchain_text_splitters import MarkdownHeaderTextSplitter
from langchain_ollama import OllamaEmbeddings
from langchain_core.vectorstores import InMemoryVectorStore
from langchain_core.tools import tool
from langchain.chat_models import init_chat_model
from langchain.agents import create_agent
from langchain_core.messages import HumanMessage

# ============ 一、构建知识库 ============
with open('./resources/评估.md', 'r', encoding='utf-8') as f:
    doc = f.read()

markdown_splitter = MarkdownHeaderTextSplitter(
    [("#", "H1"), ("##", "H2"), ("###", "H3")],
    strip_headers=False
)
documents = markdown_splitter.split_text(doc)          # 切分

embeddings = OllamaEmbeddings(model="qwen3-embedding:0.6b", dimensions=1024)
vector_store = InMemoryVectorStore(embeddings)
vector_store.add_documents(documents)                   # 向量化并入库

# ============ 二、把检索封装成工具 ============
@tool
def retrieve_docs(query: str):
    """根据用户提问检索相关文档，当用户提问'儒家思想'相关问题时使用"""
    documents = vector_store.similarity_search(query)    # 检索
    context = "\n".join(doc.page_content for doc in documents)
    return context                                      # 返回检索到的原文

# ============ 三、创建 Agent ============
model = init_chat_model("deepseek-v4-flash")
agent = create_agent(
    model,
    tools=[retrieve_docs],
    system_prompt="你是一个研究儒家思想的学者，当用户提问'儒家思想'相关问题，必须调用工具检索文档，根据文档回答，不能自己编造答案，答案可以直接引用原文"
)

# ============ 四、问答 ============
response = agent.invoke(
    {"messages": [HumanMessage("论语中教育的目的是什么？")]}
)
print(response["messages"][-1].content)
```

### 2.2 Agentic RAG 的妙处

- **模型自主决策**：模型判断「这个问题需要查资料吗？」→ 需要就调 `retrieve_docs` 工具，不需要就直接回答。检索不再是固定步骤。
- **工具描述引导检索**：`@tool` 的 docstring 告诉模型「什么时候该用这个工具」，`system_prompt` 进一步约束「必须基于文档、不得编造」。
- **可扩展**：可以再加「查询数据库」「调外部 API」等其他工具，模型会在多种工具间自主选择。

对比手动拼接，Agentic RAG 把「要不要检索、检索什么」的决策权交给了模型，是更智能的形态。

---

# 三、生产级完整流水线

你项目 `hm-insurance` 的 `day09/01.rag_pipeline.ipynb` 展示了一条**完整的保险条款 RAG 流水线**，包含 6 个步骤（摘自练习代码）：

### 3.1 流水线全景

```
① 查询保险产品 → ② 解析条款 PDF → ③ LLM 优化 Markdown
→ ④ 父子块切分 → ⑤ 入库(Milvus+数据库) → ⑥ 检索
```

### 3.2 步骤 ①：查询保险产品及其条款文件

```python
async with AsyncSessionFactory() as session:
    service = ProductService(session)
    products = await service.list_products()
    product = products[0]                 # 拿到产品及其条款 PDF 文件名
    print(product.clause_name)            # '信美相互星辰守护B款少儿重疾险条款.pdf'
```

### 3.3 步骤 ②：解析 PDF（MinerU）

```python
from mineru import MinerU

client = MinerU(settings.rag.mineru_token)
result = client.extract(f"../../data/raw/kb/{product.clause_name}")
result.save_markdown(f"../../data/processed/kb/{product.clause_name}.md")
```

### 3.4 步骤 ③：LLM 优化 Markdown（文档优化）

PDF 里的表格解析后常错乱，用 LLM 修复标题层级和格式：

```python
from langchain.chat_models import init_chat_model

MARKDOWN_OPTIMIZATION_PROMPT = """
下面这份Markdown文档是从保险条款PDF解析得来，由于PDF中的各个小节是以表格形式存在，
所以解析时出现错乱。你分析内容，帮我转为格式正确的Markdown，特别是标题编号要正确。
- 标题等级要从1级标题开始，逐层增加，目录和文档名不计入标题等级。
- 输出结果中不要包含正文开始之前的部分。
- 输出结果只包含Markdown正文，不要解释或代码围栏。
- 不要修改保险条款。
"""

llm = init_chat_model("deepseek-v4-flash", max_tokens=100000)
response = llm.invoke([
    {"role": "system", "content": MARKDOWN_OPTIMIZATION_PROMPT},
    {"role": "user", "content": result.markdown},
])
markdown = response.content        # 优化后的规范化 Markdown
```

> 这是生产 RAG 的常见技巧：**用 LLM 清洗文档**，把不规范的解析结果转成结构良好的 Markdown，后续切分和检索才准确。

### 3.5 步骤 ④：父子块切分（Parent-Child Chunking）

这是高级切分策略——**两级切分**：

```python
from langchain_text_splitters import MarkdownHeaderTextSplitter, RecursiveCharacterTextSplitter

# 父块切分器：按 Markdown 标题，得到「小节」（语义完整的大块）
markdown_splitter = MarkdownHeaderTextSplitter(
    headers_to_split_on=[("#", "h1"), ("##", "h2"), ("###", "h3"), ("####", "h4")],
    strip_headers=True,
)

# 子块切分器：递归切分，得到「小块」（用于精确检索）
child_splitter = RecursiveCharacterTextSplitter(
    chunk_size=500,
    chunk_overlap=50,
    separators=["\n\n", "\n", "。", "；", ";", "，", ","],
    keep_separator="end",
)

# 先用 markdown 切分得到父块
sections = markdown_splitter.split_text(markdown)
# 再对每个父块用递归切分得到子块
for section in sections:
    children = child_splitter.split_documents([section])
```

**为什么父子块？**

- **子块（child chunk）**：小块，向量化后**精确检索**，召回最相关的片段。
- **父块（parent chunk）**：大块，上下文完整，**作为最终喂给模型的上下文**。

检索时「命中子块 → 返回其父块」，既保证了检索精度，又保证了上下文的完整性，避免「只给模型一句孤零零的片段」。

### 3.6 步骤 ⑤：入库（Milvus + 数据库）

子块向量存入 Milvus，父块存入关系型数据库：

```python
from langchain_ollama import OllamaEmbeddings
from langchain_milvus import Milvus, BM25BuiltInFunction

embeddings = OllamaEmbeddings(model="qwen3-embedding:0.6b", dimensions=1024)

vector_store = Milvus(
    embedding_function=embeddings,
    collection_name="insurance_collection",
    builtin_function=BM25BuiltInFunction(analyzer_params={"type": "chinese"}),
    vector_field=["dense", "sparse"],
    connection_args={"uri": settings.rag.milvus_url},
    auto_id=True,
)
vector_store.add_documents(child_chunks)     # 子块向量入库

# 父块存入数据库（PostgreSQL），用于检索后返回完整上下文
repository.add_all(parent_chunks)
```

### 3.7 步骤 ⑥：检索（父块检索器）

```python
from app.rag.retriever import ParentChunkRetriever

retriever = ParentChunkRetriever(vector_store)
chunks = await retriever.retrieve("等待期是多久", 5, 1)   # 检索并返回父块
```

`ParentChunkRetriever` 封装了「检索子块 → 映射回父块」的逻辑，对上层暴露简单的检索接口。

---

# 四、完整流水线小结

把整条链路串起来，一张图看懂生产级 RAG：

```
① 查产品 → ② MinerU 解析 PDF → ③ LLM 优化 Markdown
        → ④ 父子块切分（MarkdownHeader 切父块 + Recursive 切子块）
        → ⑤ 子块向量入 Milvus，父块入数据库
        → ⑥ 检索（命中子块，返回父块）
```

关键设计：

1. **LLM 文档清洗**：解析后的脏 Markdown 用 LLM 规范化，是检索质量的前提。
2. **父子块切分**：检索用小块（准），回答用大块（全），是生产 RAG 的重要优化。
3. **混合检索 + 向量库**：Milvus 存稠密（语义）+ 稀疏（关键词）双向量，混合检索召回。
4. **向量库 + 关系库分工**：Milvus 管向量检索，PostgreSQL 管父块原文和业务数据。

---

# 小结

本篇是 RAG 系列的收官，把前面所有环节串成可落地的方案：

1. **Agentic RAG**：把「检索」封装成 `@tool` 交给 Agent，让模型自主决定何时检索，比手动拼接更智能。
2. **生产级流水线 6 步**：查询 → 解析 → LLM 优化 → 父子块切分 → 双库入库 → 检索。
3. **两个关键技巧**：LLM 清洗文档、父子块（Parent-Child）切分，是提升检索质量与回答质量的核心。

> 本篇示例摘自练习代码 `hm-insurance/agent-service/notebooks/day07/09.RAG Agent.ipynb`、`day09/01.rag_pipeline.ipynb`。
