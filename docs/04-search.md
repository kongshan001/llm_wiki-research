# 搜索系统：RRF 混合检索、BM25 + 向量融合

## 概述

搜索系统采用 **Reciprocal Rank Fusion (RRF)** 融合词法搜索和向量搜索，兼顾精确匹配和语义理解。

## 搜索架构

```
用户查询 "attention mechanism"
    │
    ├──→ BM25 词法搜索 ──────────────────┐
    │   分词 → 词频统计 → BM25 评分     │  Top-N 列表
    │   文件名精确匹配 BONUS = 200        │
    └───────────────────────────────────┼──┐
                                        │  │
    ├──→ LanceDB 向量搜索 ───────────────┐│  │  Top-N 列表
    │   query embedding → cosine sim    │  │
    └───────────────────────────────────┼──┤
                                        │  │
                                    ┌───▼──▼────────┐
                                    │  RRF 融合      │
                                    │  K = 60        │
                                    │  fused = Σ 1/(K+rank)
                                    └───────┬────────┘
                                            ▼
                                    最终排名列表 (Top 20)
```

## Reciprocal Rank Fusion (RRF)

```typescript
const RRF_K = 60

function reciprocalRankFusion(listA: SearchResult[], listB: SearchResult[]): SearchResult[] {
  const scores = new Map<string, number>()

  // 列表 A 的排名贡献
  listA.forEach((item, index) => {
    scores.set(item.path, (scores.get(item.path) ?? 0) + 1 / (RRF_K + index + 1))
  })

  // 列表 B 的排名贡献
  listB.forEach((item, index) => {
    scores.set(item.path, (scores.get(item.path) ?? 0) + 1 / (RRF_K + index + 1))
  })

  // 按融合分数排序
  return Array.from(scores.entries())
    .sort((a, b) => b[1] - a[1])
    .map(([path]) => /* lookup result */)
}
```

**为什么用 RRF 而不是分数直接相加?**

两个列表的绝对分数不可比:
- BM25 分数范围通常是 1~400
- Cosine similarity 范围是 0~1

直接相加会让 BM25 主导。RRF 只用**排名顺序**，规避了跨量纲问题。

**同时出现在两个列表前列的文档会排名最高**。

## BM25 词法评分

```typescript
const FILENAME_EXACT_BONUS = 200
const PHRASE_IN_TITLE_BONUS = 50
const PHRASE_IN_CONTENT_PER_OCC = 20

// 评分维度:
// 1. 文件名 == 查询词 → +200 (最大!)
// 2. 标题包含短语 → +50/次 (最多10次)
// 3. 内容包含短语 → +20/次 (最多10次)
// 4. 分词 token 匹配 → TITLE_TOKEN_WEIGHT / CONTENT_TOKEN_WEIGHT
```

**文件名精确匹配权重最高**: 用户输入 "attention"，名为 `attention.md` 的页面**必须**排第一。

## 向量搜索 (LanceDB v2)

```typescript
// src-tauri/src/commands/vectorstore.rs

// v2: per-chunk 索引 (每页多个 chunk)
interface ChunkSearchResult {
  chunk_id: string      // "${page_id}#${chunk_index}"
  page_id: string
  chunk_index: u32
  chunk_text: string
  heading_path: string  // "Introduction / Background"
  score: f32
}

// 表结构: page_id + vector (FixedSizeList<Float32, dim>)
```

## 搜索结果结构

```typescript
interface SearchResult {
  path: string
  title: string
  snippet: string        // 查询词周围的上下文片段 (80 chars)
  titleMatch: boolean    // 是否在标题中
  score: number          // 融合后的 RRF 分数
  images: ImageRef[]      // 页面中的图片引用
}

interface ImageRef {
  url: string    // 图片路径
  alt: string    // alt 文本
}
```

## 搜索流程 (search.ts)

```typescript
async function search(query: string, projectPath: string): Promise<SearchResult[]> {
  // 1. 加载文件树
  const fileNodes = await listDirectory(projectPath)

  // 2. 并行执行两个搜索
  const [lexResults, vecResults] = await Promise.all([
    tokenSearch(query, fileNodes),   // BM25
    vectorSearch(query, projectPath), // LanceDB
  ])

  // 3. RRF 融合
  const fused = reciprocalRankFusion(lexResults, vecResults)

  // 4. 提取 snippet (周围 80 字符上下文)
  return fused.map(item => enrichWithSnippet(item, query))
}
```

## BM25 参数

BM25 (Best Matching 25) 是经典的信息检索模型:

$$score(D, Q) = \sum_{i=1}^{n} IDF(q_i) \cdot \frac{tf(q_i, D) \cdot (k_1 + 1)}{tf(q_i, D) + k_1 \cdot (1 - b + b \cdot \frac{|D|}{avgdl})}$$

```typescript
// LLM Wiki 中的默认值
const BM25_K1 = 1.5    // 词频饱和参数
const BM25_B = 0.75    // 文档长度归一化参数
```

## 向量配置

```typescript
interface EmbeddingConfig {
  enabled: boolean
  model: string           // e.g. "text-embedding-3-small"
  customEndpoint?: string  // OpenAI 兼容端点
  apiKey?: string
  ollamaUrl?: string      // 或使用 Ollama
}
```

## 实际使用场景

1. **聊天面板搜索**: 用户在聊天中提到某个概念，自动检索相关 Wiki 页面
2. **独立搜索视图**: 专门的搜索界面，显示融合后的排名结果
3. **RAG 增强**: 搜索结果作为上下文注入 LLM prompt
