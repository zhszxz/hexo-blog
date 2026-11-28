---
title: RAG 入门：文档加载与切分
tags:
  - LangChain
  - RAG
  - 文档加载
  - 文本切分
categories:
  - Python
  - LangChain
date: 2026-11-22 20:00:00
---

# 一、RAG 概述

### 1.1 RAG 是什么

**RAG（Retrieval-Augmented Generation，检索增强生成）** 是解决 LLM 三大痛点的核心技术范式：

| LLM 痛点 | 表现 | RAG 如何解决 |
| -------- | ---- | ------------ |
| 知识过时 | 训练数据有截止日期 | 从外部知识库实时检索最新内容 |
| 幻觉 | 编造不存在的答案 | 基于检索到的真实片段回答 |
| 缺领域知识 | 不懂企业内部文档 | 把私有文档灌入知识库 |

核心思路：**回答前先从知识库检索相关内容，再把「检索结果 + 用户问题」一起交给模型生成答案**，让模型「有据可依」。

### 1.2 两个阶段

RAG 分两个阶段（摘自练习代码 `day07/01.RAG预览.ipynb` 的结构）：

```
【离线构建知识库】
文档加载 → 文档切分 → 向量化 → 存入向量库

【在线问答】
用户提问 → 检索相关知识片段 → 拼提示词 → 调用模型生成答案
```

从第 5~7 篇，就沿着这条链路逐步展开：本篇讲「文档加载 + 切分」，第 6 篇讲「向量化 + 检索」，第 7 篇讲「完整流水线 + Agentic RAG」。

### 1.3 核心对象：Document

整个 RAG 流程中流转的基本单位是 **`Document`**，它只有两个属性：

- **`page_content`**：文本内容（切分后的片段正文）。
- **`metadata`**：元数据字典（来源、页码、标题等）。

```python
# Document 的结构示意
Document(
    page_content="这是文档的文本内容...",
    metadata={"source": "xx.pdf", "h1": "第一章", "h2": "第一节"}
)
```

后续的「切分」就是把大文档拆成多个小 Document，「向量化」就是对每个 Document 的 page_content 计算向量，「检索」就是返回最相关的 Document。

---

# 二、文档加载器

文档加载器（Document Loader）把各种格式的文件（PDF、Word、Markdown 等）读进来，转换成 `list[Document]`。

### 2.1 PyPDFLoader 加载 PDF

```python
from langchain_community.document_loaders import PyPDFLoader

loader = PyPDFLoader(
    file_path="./resources/贵州茅台研报.pdf",
    mode="single"               # single：整份 PDF 合并为一个 Document
)
doc_list = loader.load()        # 返回 list[Document]
print(len(doc_list))            # 1

for doc in doc_list:
    print(doc.metadata)         # {'source': '...', 'total_pages': 6, 'title': '...'}
    print(doc.page_content)     # PDF 的文本内容
```

要点：

- `mode="single"`：把整份 PDF 合并成一个 Document；默认 `mode="page"` 会按页拆分（每页一个 Document）。
- `metadata` 里自动带上了来源文件、页数、标题等信息，后续检索时可追溯。
- 加载后得到的 Document 通常很大，需要进一步**切分**才能用于检索。

### 2.2 MinerU 解析复杂 PDF（OCR/版面）

普通 PDF 提取对**扫描件、复杂表格、图片型 PDF** 无能为力。**MinerU** 是专门的高质量文档解析工具，能把 PDF 转成结构化的 Markdown（摘自练习代码 `day07/03.文档加载器-MinerU.ipynb`）：

```python
from mineru import MinerU

# 快速模式：无需 TOKEN
client = MinerU()
result = client.flash_extract("https://cdn-mineru.openxlab.org.cn/demo/example.pdf")
result.save_markdown("./resources/r2.md")

# 精准模式：支持更多页数、OCR，需要 TOKEN
client = MinerU(settings.rag.mineru_token)
result = client.extract("./resources/small_ocr.pdf", ocr=True)
print(result.markdown)          # 解析出的 Markdown 内容
```

- `flash_extract`：快速模式，免 TOKEN，适合简单文档。
- `extract`：精准模式，需 TOKEN，支持 OCR、复杂版面。
- 结果可 `save_markdown()` 存成 Markdown 文件，或直接取 `result.markdown`。

MinerU 的输出是**结构化的 Markdown**（带标题层级），这对下一步「结构感知切分」非常有利，是生产级 RAG 的常见选择。

---

# 三、文本切分

### 3.1 为什么要切分

模型有**上下文长度限制**，且检索需要「精准的片段」。整篇文档直接塞给模型既超长又含大量无关信息，所以要把长文档切成**小块（chunk）**，检索时只召回最相关的几块。

切分的两个关键参数：

- **`chunk_size`**：每块的最大字符数。
- **`chunk_overlap`**：相邻块之间的重叠字符数（防止一句话被拦腰切断、丢失上下文）。

### 3.2 CharacterTextSplitter（固定长度切分）

按指定分隔符 + 固定长度切分，最简单（摘自练习代码 `day07/04.文档切分-固定长度切分.ipynb`）：

```python
from langchain_text_splitters import CharacterTextSplitter

text_splitter = CharacterTextSplitter(
    separator="",          # 分隔符，空字符串表示任意位置都可切
    chunk_size=200,        # 每块最大 200 字符
    chunk_overlap=40,      # 块间重叠 40 字符
)

chunks = text_splitter.split_text(doc)
print(len(chunks))         # 切成了 N 个字符串块
```

特点：实现简单高效，但**可能在句子中间硬切**，破坏语义。例如示例里「Recur」和「xtSplitter」被切到了两个块里（注意重叠部分让上下文能衔接）。

### 3.3 RecursiveCharacterTextSplitter（递归切分，推荐默认）

持有一个**分隔符优先级列表**，按从大到小的粒度递归尝试切分，尽量在语义边界（段落、句子）处断开（摘自练习代码 `day07/04`）：

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter

text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=200,
    chunk_overlap=40,
    separators=["\n\n", "\n", "。"]   # 依次尝试：先按段落，再按换行，最后按句号
)

chunks = text_splitter.split_text(doc)
```

特点：**LangChain 官方推荐的默认切分器**，处理结构复杂、格式多样的文本表现更好，切分结果比 Character 更符合语义。

### 3.4 三种切分器对比

| 切分器 | 原理 | 适用场景 |
| ------ | ---- | -------- |
| `CharacterTextSplitter` | 单个分隔符 + 固定长度 | 简单纯文本 |
| `RecursiveCharacterTextSplitter` | 分隔符优先级列表，递归尝试 | 通用文本（推荐默认） |
| `MarkdownHeaderTextSplitter` | 按 Markdown 标题层级切分 | 结构化文档（见下） |

### 3.5 MarkdownHeaderTextSplitter（结构感知切分）

如果文档有清晰的标题结构（Markdown），可以**按标题层级切分**，每个标题下的内容是一块，并把标题层级存进 metadata（摘自练习代码 `day07/05.文档切分-结构感知切分.ipynb`）：

```python
from langchain_text_splitters import MarkdownHeaderTextSplitter

# 声明按哪些标题层级切分
headers_to_split_on = [
    ("#", "H1"),
    ("##", "H2"),
    ("###", "H3"),
]

markdown_splitter = MarkdownHeaderTextSplitter(
    headers_to_split_on,
    strip_headers=False     # False：正文中保留标题文本
)

chunks = markdown_splitter.split_text(doc)   # 返回 list[Document]
```

切分后每个 Document 的 metadata 记录了所属的标题层级：

```python
# 某块的 metadata
{"H1": "第一章 教育概述", "H2": "第一节 中外教育家及其教育思想", "H3": "（三）孔子及《论语》主要思想"}
```

特点：切分结果天然携带「章节结构」，检索时可以**按章节过滤**（如只查某章的内容），语义更完整。这就是「结构感知切分」——用文档自身的结构信息指导切分。

---

# 小结

本篇是 RAG 的第一环——**把原始文档变成可检索的 Document 片段**：

1. **RAG 原理**：检索 + 生成，解决知识过时、幻觉、缺领域知识；分「离线建库」和「在线问答」两阶段。
2. **Document**：`page_content` + `metadata` 是 RAG 流转的基本单位。
3. **文档加载**：`PyPDFLoader` 提取普通 PDF；`MinerU` 处理复杂/扫描件，转结构化 Markdown。
4. **文本切分**：`chunk_size`/`chunk_overlap` 控制块大小与重叠；`CharacterTextSplitter` 固定长度、`RecursiveCharacterTextSplitter` 递归（默认推荐）、`MarkdownHeaderTextSplitter` 结构感知。

> 本篇示例摘自练习代码 `hm-insurance/agent-service/notebooks/day07/01.RAG预览.ipynb`、`02.文档加载器-Pypdf.ipynb`、`03.文档加载器-MinerU.ipynb`、`04.文档切分-固定长度切分.ipynb`、`05.文档切分-结构感知切分.ipynb`。
